# Divi 5: global design data can fail to persist while the thing referencing it saves

**Reported against Divi 5.11.1 · WordPress multisite · PHP 8.4**

A module or group preset can be written to the database holding a reference to a global color that
does not exist and never existed. The same failure shape applies to global variables, whose write
path has less protection, not more. Divi then renders that property as an empty value. There is no
error in the UI, no PHP warning, and nothing in any log. The design silently loses that color.

This is not a display bug. The stored data is inconsistent, and it stays inconsistent.

---

## Scope — colors and variables both, but they fail differently

**They are not the same thing and they do not share a code path.** Global colors and global variables
are separate stores with separate schemas, separate endpoints and separate write functions:

| | global colors | global variables |
|---|---|---|
| stored at | `et_divi` → `et_global_data` → `global_colors` | option `et_divi_global_variables` |
| id prefix | `gcid-` | `gvid-` |
| value key | `color` | `value` |
| other keys | `folder`, `usedInPosts` | `variableType` |
| written by | `GlobalData::set_global_colors()` | `GlobalData::set_global_variables()` |
| endpoint | `POST /divi/v1/global-data/global-colors` | `POST /divi/v1/global-data/global-variables` |

**"Variables" covers six types, all of them in that one option**: `numbers`, `strings`, `images`,
`links`, `fonts` and `gradients`. Colors are deliberately *not* one of them —
`sanitize_global_variables_data()` accepts only those six and silently drops a `colors` key passed to
it.

### The blast radius is the whole collection, not one item

`set_global_variables()` writes the entire `global_variables` option with no merge. So a save that
arrives without an item does not lose *that item* — it loses **everything missing from the payload,
across all six types, in one write.** There is no per-type or per-item granularity anywhere in the
path.

On one real site this option holds **235 variables in a single row** — 99 numbers, 64 links, 41
fonts, 27 strings and 4 images. A single stale or partial payload replaces all of it.

Colors do not have this exposure, because `set_global_colors()` merges — **except when the store is
currently empty**, which is exactly the state a new site is in.


The underlying shape is the same for both: **the data and the thing that references it are written by
different requests, and nothing enforces that the data lands first.** But the two are not equally
exposed, and the observed damage is not evenly spread.

| | global colors | global variables |
|---|---|---|
| can silently fail to persist while the UI reports success | **yes** | **yes** |
| observed leaving a dangling reference behind | **18, across 8 sites** | **0** |
| write merges with what is already stored | yes — **except when the store is empty** | **never; always replaces** |
| can bail on an internal capability check and return nothing | no | **yes** |

A sweep of every site carrying a Divi 5 preset store found **18 dangling color references across 8
sites and 5 separate installs, and zero dangling variable references** — including on a design
sandbox with 285 references and heavy variable use, which is the strongest single sample.

**So the variables path has strictly weaker protection in code, yet colors are where the damage shows
up.** The likely reason is simply that colors are used far more, and that a color is commonly created
mid-flow while a variable is usually created deliberately in its own manager. A separately measured case does exist for variables, and it was a **number**: created through the
UI, reported as saved, and never present in `et_divi_global_variables`. An identical number
variable created minutes later saved normally. Nothing about that failure is specific to numbers —
all six types share the one option and the one write function.

**There also appear to be two distinct causes, and only the first is proven here.** The reproduction
and timeline below cover the save race. Separately, several sites carry dangling ids in *post
content* — the same UUID-form ids repeated across four sites — which looks like imported layouts
referencing colors the import never created. That is a plausible second cause and is **not**
demonstrated in this report.

---

## Summary

Global **colors** and global **presets** are saved by two independent REST endpoints with no ordering
guarantee and no referential integrity between them:

| what | endpoint |
|---|---|
| colors | `POST /divi/v1/global-data/global-colors` |
| variables | `POST /divi/v1/global-data/global-variables` |
| presets | `POST` → `GlobalPresetController::sync` |

A preset save persists immediately. The colors save fires on its own separate trigger. **If a color
is created in the builder and used in a preset before the colors request fires, the preset is stored
with a `gcid-` reference to a color the server has never seen.**

Three separate code paths then make the failure silent rather than loud.

---

## Reproduction

On a site with no global colors yet:

1. Open the Visual Builder on any page.
2. Create a new global color.
3. Without leaving the builder, open a **Text** module → **Border** → line color, and choose that new
   color.
4. Save it as a **preset**.
5. Reload the page.

**Expected:** the preset carries the color.
**Actual:** the preset exists and references `gcid-<id>`; the color is absent from
`et_divi['et_global_data']['global_colors']`; the border renders with no color.

Doing the same sequence a second time often succeeds, because by then the colors request has fired
for unrelated reasons. **That intermittency is the race, not a different bug.**

---

## Evidence

Reconstructed from the stored timestamps on a clean test site — `created`/`updated` on each preset,
`lastUpdated` on each color:

```
15:23:04  PRESET  "Section Preset 1"  created
15:23:08  PRESET  "Text Preset 1"     created
15:23:12  PRESET  "Text Preset 2"     created
15:24:20  PRESET  "ET Test"           created   → references gcid-vlv8h1vdq8
15:24:48  PRESET  "ET Test"           updated   → references gcid-vlv8h1vdq8
15:25:03  PRESET  "ET Border"         created   → references gcid-lg4c6srsiy
17:50:55  COLOR   gcid-lg4c6srsiy     written   ("ET TEST 2", #8500ff, status active)
17:51:37  PRESET  "ET Border"         updated   → references gcid-lg4c6srsiy
```

**`gcid-vlv8h1vdq8` was never written. It is not in the colors store at any point.** The only colors
write on this site is at 17:50:55, two and a half hours later, for a different id.

Final state of that site:

```
et_divi['et_global_data']['global_colors']   1 color   (gcid-lg4c6srsiy)
et_divi_builder_global_presets_d5            2 presets referencing colors:
                                               gcid-lg4c6srsiy   resolves
                                               gcid-vlv8h1vdq8   DANGLING
et_divi_global_variables                     a:0:{}
```

Note the surviving pair also shows the correct order — **the color was written 47 seconds before the
preset that references it was updated.** When the colors request fires first, the data stays
consistent. Nothing else differs between the two cases.

---

## Why it is silent — three independent paths

### 1. `set_global_variables()` returns void and can bail without telling anyone

`includes/builder-5/server/Packages/GlobalData/GlobalData.php`

```php
public static function set_global_variables( array $data ): void {
    if ( ! current_user_can( 'edit_theme_options' ) || ! et_pb_is_allowed( 'variables_manager' ) ) {
        return;                                            // no error, no return value
    }
    ...
    et_update_option( 'global_variables', $data, false, '', '', true );   // replaces the whole set
}
```

Two problems in one function. It **returns `void`**, so a caller cannot distinguish "saved" from
"refused". And it **replaces the entire variables collection** rather than merging — there is no
equivalent of the merge branch that `set_global_colors()` has, so any client posting a stale or
partial set destroys everything missing from it.

### 2. The endpoint reports success unconditionally

`includes/builder-5/server/Packages/GlobalData/GlobalDataController.php`

```php
public static function update_global_variables( WP_REST_Request $request ): WP_REST_Response {
    $global_variables = $request->get_param( 'global_variables' );

    GlobalData::set_global_variables( $global_variables );   // may have done nothing

    return self::response_success( GlobalData::get_global_variables() );
}
```

The browser is told the save succeeded whether or not anything was written.

*(Observed separately: a global variable created through the UI reported success and never appeared
in `et_divi_global_variables`. An identical variable created minutes later saved normally.)*

### 3. `sanitize_global_colors_data()` drops entries silently

`includes/builder-5/server/Packages/GlobalData/GlobalData.php`

```php
foreach ( $data as $id => $item_data ) {
    if (
        'undefined' === $id ||
        empty( $item_data ) ||
        empty( $item_data['color'] ) ||
        substr( $id, 0, 5 ) !== 'gcid-'
    ) {
        continue;                                          // dropped, no notice
    }
```

A color arriving without a `color` value is discarded while the rest of the payload saves.

### And the client posts its whole store, not a delta

`includes/builder-5/visual-builder/build/global-data.js`

```js
is = (e, t) => {
  const s = ir(t.getState());                  // ir = state.globalColors — the entire store
  loggedFetch({ method: "POST",
                restRoute: "/divi/v1/global-data/global-colors",
                data: { global_colors: s } }, true).catch(e => { console.log(e) })
}
```

The response is discarded and failures go only to `console.log`. Combined with §2, a failed or
never-fired colors save is invisible to the user.

---

## One additional note on `set_global_colors()`

Colors are better protected than variables, but not completely:

```php
if ( $already_sanitized && ! empty( $global_data['global_colors'] ) && is_array( $global_data['global_colors'] ) ) {
    $global_data['global_colors'] = array_merge( $global_data['global_colors'], $data );
} else {
    $global_data['global_colors'] = $data;      // replace all
}
```

The merge is skipped when `global_colors` is currently empty — so on a site that has no colors yet,
**the first write is a replace.** That is exactly the state a new site is in, which is where this was
observed.

---

## Impact

- A preset silently loses a color, and the loss is only visible by comparing the preset store against
  the colors store.
- The damage persists. Every page using that preset renders without the color, indefinitely.
- It is worst on **new sites**, where the colors store starts empty — which is also where users are
  most likely to be creating colors and presets in the same session.
- For anyone building on Divi 5 programmatically, presets and variables cannot be treated as reliably
  written without reading them back.

---

## Suggested fixes

1. **Give `set_global_variables()` a return value** and have the controller report a real failure
   instead of `response_success()` unconditionally.
2. **Merge rather than replace in `set_global_variables()`**, matching `set_global_colors()`.
   This is the highest-value change of the five: as written, one stale payload can drop every
   variable of every type in a single write, and sites accumulate hundreds of them in that one row.
3. **Remove the `! empty(...)` condition** from the colors merge branch so the first write on a new
   site merges like every other write.
4. **Enforce referential integrity on preset save** — if an incoming preset references a `gcid-` or
   `gvid-` id that does not resolve, either reject the save with a clear message or persist the
   referenced color from the same request.
5. **Send colors and presets in one transaction**, or have the preset save carry the colors it
   depends on.

Item 4 alone would turn this from silent corruption into an actionable error.

---

## Detecting it on an existing site

A dangling reference is straightforward to find: collect every `gcid-`/`gvid-` id appearing in
`et_divi_builder_global_presets_d5` and in post content, then check each against
`et_divi['et_global_data']['global_colors']`, `et_divi_global_variables`, and Divi's five built-in
customizer colors (`gcid-primary-color`, `gcid-secondary-color`, `gcid-heading-color`,
`gcid-body-color`, `gcid-link-color`).

Anything left over is referenced but not stored.

We have this implemented as a read-only report in a GPL fork of the *Reset Divi Presets* plugin, and
are happy to share it if it would help reproduce or verify a fix.
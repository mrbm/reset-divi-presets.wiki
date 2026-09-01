# Reply to: "is the global color saved, or just created?"

Good question, responding to the question  found a second problem that wasn't reported. Short answer first, then the detail.

## The short answer

**It was the first time that color was ever created on that site, and it never reached the database
at all.** Not saved once and lost on a later save — never there. `gcid-vlv8h1vdq8` has never been in
`et_divi['et_global_data']['global_colors']` at any point.

And the site had **zero** global colors at that moment. The only colors write it has ever received
came 2.5 hours later, for a different color, and that one saved fine.

## Why "first time" is not the same as "second time" — and why the user can't tell

This is the part worth separating out, because what the person is *doing* and what your code is
*doing* diverge here, and nothing on screen bridges the gap.

**What the user thinks is happening.** First time: "I'm creating a color." Second time: "I'm
changing a color I already made." Two different intentions, both of which they'd describe as
"saving". They have no reason to think those go down different paths.

**What's actually happening.** For colors, they go down *literally different branches*:

```php
if ( $already_sanitized && ! empty( $global_data['global_colors'] ) && is_array( $global_data['global_colors'] ) ) {
    $global_data['global_colors'] = array_merge( $global_data['global_colors'], $data );  // every later write
} else {
    $global_data['global_colors'] = $data;                                                // the FIRST write
}
```

The merge is skipped when the store is currently empty. So **on a brand-new site the very first
write is a straight replace, and every write after that is a merge.** The riskier branch is the one
that only ever runs on new sites — which is exactly where people are creating colors and presets in
the same sitting, and exactly where we hit this.

**The dot to connect:** a user creating their first-ever color is, without knowing it, the only user
who exercises the replace branch. Nothing in the UI marks that moment as different.

## On "saved or just created" — for colors those are the same act

**What the user does.** They open the color picker, pick a color, and it appears in the palette.
There's no Save button in that flow, no "unsaved changes" marker, and saving the *page* doesn't
flush the colors store either.

**What happens behind the scenes.** Adding the color to the palette is itself what dispatches
`ADD_GLOBAL_COLOR`, and that action is what fires the POST to
`/divi/v1/global-data/global-colors`. There is no separate save.

**So the honest answer is that the user cannot have "just created" without saving — the two are one
action.** If there *is* a commit step in that UI we've missed, please tell us, because it would move
where we think the bug lives rather than remove it.

## The asymmetry that makes this confusing — colors and variables behave oppositely

This is worth knowing because a user reasonably assumes they work the same way. They don't:

| | global **colors** | global **variables** |
|---|---|---|
| how many actions can change it in the browser | 6 | 10 |
| how many of those send anything to the server | **all 6** | **1** (`SAVE_GLOBAL_VARIABLES`) |
| is there a save step the user can skip? | **no** | **yes** |
| does the server merge with what's stored? | yes — *except the first write* | **never; always replaces** |

For variables, nine of the ten actions — add, update, delete, reorder, reset, restore — change the
browser's copy and send nothing. Only an explicit save posts.

**The dot to connect:** for colors, "I made a color" means it was sent. For variables, "I made a
variable" means it was *not* sent until something saves. Same mental model, opposite behaviour, no
visual difference.

## The second problem, which your question led us to: two tabs

We hadn't reported this one. It doesn't depend on the timing race at all, and it looks easier to hit.

**What the user does.** Leaves the builder open in one tab, opens the same site in a second tab, and
works in both. Or just leaves a tab open for an hour while something else changes the data.

**What happens behind the scenes.** The browser posts its **entire store**, not the thing that
changed — for colors `{ global_colors: <all of them> }`, for variables
`{ global_variables: <all of them> }`. Each tab's store is a snapshot from when that tab loaded.

So: Tab A creates color X and posts `{existing, X}`. Tab B never saw X; the next time Tab B saves,
it posts `{existing, Y}` — **without X**.

- **Colors survive this**, by luck rather than design: the server merges, so X is still there
  afterwards. Except on that first-ever write, where it replaces.
- **Variables do not.** `set_global_variables()` replaces the whole collection, so Tab B's stale
  snapshot **deletes X**, along with anything else added since Tab B loaded. Success is reported.
  Nothing is logged.

**And there's no validation anywhere in that path.** The variables write doesn't read what's stored
first, doesn't compare, doesn't check for a lost item, and doesn't version the payload — so there's
nothing that could detect a stale writer. On one real site that option holds **235 variables in a
single row**; one stale tab replaces all of them with its own snapshot.

We haven't run this reproduction — we're describing it from the code paths, so please sanity-check
it — but if it holds, it's a bigger everyday risk than the race we originally reported, because it
needs nothing unusual from the user.

## Where our research runs out

We don't have your source. We read the **minified production bundles** off our own server
(`visual-builder/build/global-data.js`, `middleware.js`), so identifiers are mangled and we're
inferring intent from structure. Two limits that follow:

- We can say those actions are absent from that store's effect map. We **can't** say nothing
  elsewhere in the app sends a request for them — a component could do its own fetch, and we
  wouldn't see it from where we looked.
- We may simply have missed a path. Minified code doesn't advertise its callers.

Take everything above as "what the shipped bundle appears to do", and correct us where you can see
the real thing.

## What we'd fix first

Of the five suggested fixes in the report, these two:

1. **Enforce referential integrity on preset save.** If an incoming preset references a `gcid-` or
   `gvid-` that doesn't resolve, either reject it with a clear message or persist the referenced
   color from the same request. This one covers *every* branch of the original bug — it doesn't
   matter which of the three things went wrong in the browser, because the inconsistent state is
   caught at the point it would be written.
2. **Make `set_global_variables()` merge instead of replace**, matching what
   `set_global_colors()` already does. As written, one stale payload drops every variable of every
   type in a single write, which is the two-tab problem above.

## Where we are, and what we can still do

The state we can prove: a preset was saved through the presets endpoint holding a `gcid-` the colors
endpoint had never received — twice, 28 seconds apart — and nothing warned anyone, then or since.

What we can't prove is *which* of three things happened in the browser that day, because nothing is
logged:

1. the create never reached `ADD_GLOBAL_COLOR` (there's a preview/editing state that sends nothing);
2. it did, and the reducer's own guard dropped the color from the payload;
3. it did, the request fired, and it failed — the response is discarded and errors reach only
   `console.log`.

Happy to run a Network capture if it helps, though it really only settles (1): (2) and (3) are
intermittent, so a run that works proves nothing.

**The one question only you can answer: is there a commit step in the Global Colors UI that a user
can skip?** We couldn't find one, but that's exactly the kind of thing minification hides.
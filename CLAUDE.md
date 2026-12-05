# K8Foodie: notes for Claude

## Open items: raise these with Walt at the start of a code session

- **Cooked / raw toggle (Walt, 6 Dec 2026).** When he added chicken, there was no cooked or raw choice for the weight. The app only shows Raw / Cooked when the food has a cook correction (`hasCook` in index.html: `cook` other than 1), and most cloud-library foods, like Lilydale chicken thigh, have none. He wants a cooked / raw choice for foods like chicken. Talk it through with him before building; he didn't want it changed on the night.

Remove an item from this list once it's done or Walt drops it.

The site is one page (`index.html`), published by GitHub Pages from `main`. Each change is a new rev: bump the number in `<title>`, add a line to the rev notes in the `meta` span, and update `README.md`.

## Logging food to Walt's diary

Walt's diary lives in Supabase, so add entries with the Supabase connector, not by clicking the site.

- Supabase project: K8Foodie, id `ricoghivfzatowmhtogb`.
- `public.foods` is the food library. Useful columns: `id`, `short_text`, `full_desc`, `brand`, `serve` (grams or mL in one serve), `nutrition` (per 100 g: kj, p, f, c ...), `deleted`.
- `public.user_data` is one row holding the whole diary in `data` (jsonb), plus `changed_at` (ms), `device` and `updated_at`.
  - `data.days` has keys like `d0`, `d-1` and `d2`, and each is an array of entries.
  - `data.anchor` (YYYY-MM-DD) is the date `d0` stands for. If it is missing, `d0` = 2026-12-05 (data saved before rev377).
  - `data.nid` is the next free entry id.

**Day keys.** Key = `d` + (days from `data.anchor` to the wanted date). The page moves the anchor to the real day each time it opens, so always read the anchor first. The day changes at 4 am, so "tonight" after midnight means the day before.

**Entry shape.**

```
{"f": <food id>, "g": <g or mL per serve>, "q": <quantity>, "r": null,
 "t": <ms timestamp of the meal time, Melbourne time>, "u": true,
 "id": <data.nid>, "tot": true, "meal": "b"|"l"|"d"|"s"}
```

Always include `"q": 1, "tot": true` for a typed weight. Without them the page splits the weight into serves (100 g of a 20 g-serve sauce shows as 5 x 20 g).

Water is food 99, in 250 mL glasses.

**Steps.**
1. Find the food, trying the search without spaces or apostrophes too ("zaatar").
2. Confirm the amount with Walt. When telling him what was added, give only each item's name and weight (g or mL). No kilojoules, protein or meal totals unless he asks for them.
3. Read `changed_at`, `anchor` and `nid`.
4. Run one UPDATE that does all of this:
   - appends the entry to that day's array;
   - sets `nid` to nid + 1;
   - sets `changed_at` to now in ms;
   - sets `device` to 'Claude (direct database edit)';
   - sets `updated_at` to now().

   Add `where changed_at = <value read>` so you never write over a newer change. If no row updates, read again and retry.
5. Check what the UPDATE returned.
6. Tell Walt to reload the page on any device where it is open.

**Moving an entry.** Filter it out of its day by `id`, then append it to the new day with a new `t`, under the same guard.

**Food not in the library.** Ask Walt for its nutrition panel, or look it up on Coles. Never invent values.

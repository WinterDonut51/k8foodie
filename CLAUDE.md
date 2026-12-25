# Foodie: notes for Claude

**The app is called Foodie (Walt, 24 Dec 2026, rev534): "I just want to chase out the K8 foodie. It's just called foodie."** Every screen, the page `<title>` ("Foodie - Prototype revNNN"), the README and commit messages say Foodie; build files are `Foodie-revNNN.html`. Never write "K8Foodie" in anything Walt sees. Kept on purpose: the web address `/k8foodie/`, the Supabase project name K8Foodie, the `k8` schema, the localStorage keys (`k8foodie-prototype-data-v1`, `k8-...`) and the export marker `app:'K8Foodie'` - renaming those loses saved data.

**Three names only (rev534):** Short description, Brand, Full description. Short text is not shown or searched any more (the `short_text` column still exists; leave it alone).

**Blank versus dash (Walt, 24 Dec, not built yet):** a blank figure = not known yet and wanted (it will prompt him); a dash = checked, nothing to find (never prompts).

## Open items: raise these with Walt at the start of a code session

- **Nutrition panel photos waiting (rev392, kept since rev393).** Walt photographs a packet's nutrition panel with the purple camera in Edit ingredient. The photo is in bucket `food-photos` under `panels/`, and the food's `public.foods.panel_photo` points at it. At the start of a code session, run `select id, full_desc, panel_photo from public.foods where panel_photo is not null and (panel_read_at is null or panel_read_at < panel_photo_at);`. If any come back, offer to read them:
  - Fill the nutrition per 100 g exactly as the panel shows.
  - Ask Walt whether a cook correction factor applies.
  - If the photo and the values agree, verify the food: set `app_approved` to true and `app_approved_at` to the date. Walt OK'd this on 6 Dec.
  - Then set `panel_read_at` to now(). Keep the photo: never clear `panel_photo` or delete the file (Walt, 6 Dec: "Keep them").

  If a photo is blurry or cut off, ask for a clearer one and change nothing.

- **Black coffee (food 7348), waiting on Walt (6 Dec).** Walt will measure the mL of his work black coffee in a couple of days. Then set its serve, check the values, and verify it only with his OK. The CSR Coffee recipe (7349) uses 150 mL of it.

Remove an item from this list once it's done or Walt drops it.

The site is one page (`index.html`), published by GitHub Pages from `main`. Each change is a new rev: bump the number in `<title>`, add a line to the rev notes in the `meta` span, and update `README.md`.

## Protein shake: working out the amounts

When Walt asks for a protein shake, use his recipe **Protein Shake** (id 7485 in `data.recipes`). It lists every allowed ingredient at 0, except Water at 500 mL (a placeholder; set the water by taste and thickness):

- a2 Milk Full Cream 7106
- Water 99
- NitroTech protein powder 7124
- Fennec frozen wild blueberries 7055
- PBfit peanut butter powder 7115
- Farmers Union Greek High Protein yoghurt 7151
- Essential Hemp seeds 7096
- Nestle MILO 7107
- Creative Gourmet frozen banana 7048

Steps:

1. Run `select k8.shake_info();` (read only). It returns today's totals, the targets, the gap and these ingredients per 100 g or mL. He asks with words like "ingredients for protein shake" or "give me the recipe ingredients for a protein shake to achieve my targets".
2. Water in a shake is just the amount that makes it work well and taste great (Walt, 6 Dec: "Water doesn't have to be a minimum. It is just an amount to make the shake actually work well and taste great."). There is no fixed amount and no minimum: set it by consistency and taste. Never cut it to fit a nutrition target (water has none).

   Most shakes use water and protein powder (a 42 g scoop, or a sensible part of one). The Choc milk and no-powder options below are the exceptions.
   - Double scoop (Walt, 6 Dec: "There is the option to have a double hit of protein powder. Can you factor that into all the recipes, please?" / "obviously scaling the liquids to suit."): every powder group, Choc milk included, can take one scoop (42 g) or two (84 g). Use two when the protein gap is big (more than about 50 g still to go) and there is kJ room. Scale the liquid to suit: about 480 mL for two scoops, plus the fruit and yoghurt allowance, so it is not too thick or too sweet.
3. Pick ONE flavour group, the one that best fits the gap, and use only its ingredients. The powder is Double Rich Chocolate. Walt, 6 Dec: "grouped combinations of ingredients based off good flavor, not just random". Name the group when you answer.
   - Choc banana: banana, milk, MILO, hemp seeds (carbs).
   - Choc peanut butter banana: PB powder, banana, milk, hemp seeds (carbs and protein).
   - Choc berry: blueberries, Greek yoghurt, a little milk, hemp seeds (lighter, fewer kJ).
   - Choc peanut butter: PB powder, milk, MILO, hemp seeds (fat and kJ, few carbs).
   - Choc berry banana: blueberries, banana, milk (carbs, fresh and fruity).
   - Choc malted milkshake: plenty of milk, MILO (creamy; kJ, carbs and some fat).
   - Choc peanut butter and berry: PB powder, blueberries, milk, hemp seeds (protein and carbs, like peanut butter and jam).
   - Choc banana yoghurt: Greek yoghurt, banana, a little milk (lots of protein, low fat).
   - Choc berry hemp: blueberries, hemp seeds, Greek yoghurt (fat with light carbs).
   - Lean choc: powder and water, a splash of milk at most (when the gap is small; mostly protein).
   - Choc milk: milk and protein powder only; water optional, just to thin it (Walt, 6 Dec: "They should also be the option to just have milk and protein powder.").
   - Without protein powder (Walt, 6 Dec: "recipes without the protein powder, really. Again, it needs to taste nice though with a good consistency."). Use when protein is already covered, or when he asks:
     - Banana malt smoothie: banana, milk, MILO (water to thin).
     - Peanut butter banana smoothie: PB powder, banana, milk (PB powder still adds protein).
     - Berry yoghurt smoothie: blueberries, Greek yoghurt, water or milk, hemp seeds.
     - Berry banana smoothie: blueberries, banana, Greek yoghurt, water.
     - Liquid ratio (researched 6 Dec, Walt: "it might be worth doing some research on that protein to establish what the ratio of milk or water actually is"): MuscleTech's 8 Hour protein label says 1 scoop in about 240 mL (8 oz) of cold water or skim milk (2 scoops in 480 mL); NitroTech whey says 1 scoop in about 180 mL (6 oz). Check the tub. For a blended shake add about 50-100 mL more for each cup (about 150 g) of frozen fruit or yoghurt. Less liquid = thicker, more = thinner; set it so it tastes great.
   - Hemp seeds (Walt, 6 Dec: "add the hemp seeds into a few more groups just because of the fiber") are in six groups and may join any group. Use 1 to 2 tablespoons (10 to 20 g); they are about half fat, so leave them out when fat is near its limit. Hulled hemp seeds have little fibre (about 4 g per 100 g, not on the packet), so blueberries (4.3 g per 100 g) and banana (2.4 g) add more.
   - Milk is optional in every group (Walt, 6 Dec: "The milk doesn't always necessarily need to be added into it. It's an option."). Use it only when the numbers need it or for creaminess. The malted milkshake is the exception: milk is the point of it.

   Why these groups (flavour notes, from smoothie and pairing guides):
   - Chocolate and peanut butter are the classic pair: both are roasted, so they share toasty notes, and their fats feel alike.
   - Banana suits chocolate, peanut butter and MILO. It sweetens and makes the shake creamy, and frozen it makes it thick and cold without ice watering it down.
   - Blueberries give a bright, fresh contrast. Greek yoghurt's tang suits berries and banana but can fight rich chocolate on its own, so yoghurt only goes in with fruit.
   - MILO (chocolate malt) deepens the chocolate and goes with banana and peanut butter, not with berries or yoghurt.
   - Hemp seeds are mild and nutty: fine with peanut butter, and blueberry, hemp and yoghurt is a known mix. Keep them small (1 to 2 tablespoons).
   - Keep the chocolate up front. Use one fruit per shake and two or three add-ins at most. See the liquid ratio above for thickness. Milk makes it creamier.

   Add the group's ingredients, each in a real amount: a cup of milk, a banana, a handful of berries. Never tiny token amounts. Walt's example: "a combination of banana, protein powder, water, and a little bit of milk".
4. Protein is the focus and may go over. Keep Energy (kJ) to a minimum, never over target, as long as the shake still tastes really great. Carbs and Fat: keep to a minimum, never chase them; the day may rise to about 75% of their targets, never aim for the last 25%. Stay under the caffeine limit.
5. Tell Walt the amounts and what the day's totals become.
6. Log it in Snacks only when he says so: one `k8.log_food(null, <amount>, 1, 's', now(), <id>)` per ingredient (water is id 99).

If the gap is too big for one shake he can drink, say so and give the best shake you can.

## Logging food to Walt's diary

Walt's diary lives in Supabase, so add entries with the Supabase connector, not by clicking the site.

### Fast way: exact steps (the voice skill uses the same text)

Trigger words: "hi foodie", "log food", "record", "can you please record".

Use only the Supabase connector's SQL tool, on project `ricoghivfzatowmhtogb`. Not GitHub, not the website.

**One call per item.** Don't read any table first, don't look anything up and don't plan: the server does the finding, amounts, meal, day and safety checks. Then say the `say` text from the result, word for word, and stop.

#### What he says, and the one call to make

| He says | Call |
|---|---|
| "record / log food / hi foodie ... <food and amount>" | `select k8.record('<his words exactly>');` |
| Two or more items in one sentence | one `k8.record('...')` per item |
| "undo", "take that off", "that was wrong" | `select k8.undo_last();` |
| "is X in the library?" | `select k8.find_food('X');` |
| "it's not in the library, create a new one" | `select k8.new_food('<name>', '<brand or null>', <serve g or mL or null>, <true if a drink>);` |
| "call that <word> from now on" | `select k8.add_alias('<word>', <food id>, <usual g or mL or null>);` |
| "ingredients for protein shake", "give me the recipe ingredients for a protein shake (to achieve my targets)" | `select k8.shake_info();` then work out the amounts (see "Protein shake" above) |

`k8.record` understands amounts ("200 grams", "2 glasses", "3 red bulls"), meals ("for dinner") and "yesterday". With no meal named, it uses the clock and his meal windows. The day changes at 4 am.

#### What the result means

- `logged: true`: say `say` ("Added Red Bull Energy Drink 250 mL x3"). Nothing more.
- `status: 'choose'`: say `say` ("Which one: ...?"). When he answers, call `select k8.log_food(null, <amount per item or null>, <qty>, null, now(), <id of his choice>);`, say its `say`, and offer once: "Want me to remember '<his word>' for that?"
- `status: 'not_found'`: say `say` ("Hey, I can't find that. What was that again? And is it in the library?"). If he says it again differently, call `k8.record` again. If he says it isn't in the library and to create it, call `k8.new_food(...)` and say its `say`.
- `status: 'no_nutrition'`: say `say`. It's in the library as Incomplete, so it is NOT added to the day.
- `status: 'exists'` (from `new_food`): say `say`, then `k8.record` it if he wants it logged.

#### Rules

- Only library foods with nutrition go into a day; the server enforces this. Never write to `public.user_data` or `public.foods` yourself, never invent a food or nutrition, and never swap in a similar food.
- Sample foods don't count.
- A new food goes in as Incomplete: no nutrition, not verified, no location. Walt adds the photo and label and verifies it later.
- Log what he says he ate. Never log less to make the numbers look better. For a range ("one or two"), ask which.
- No kilojoules, protein or totals unless he asks. The one exception: the result's `item`, `day_totals` and `targets` show an item is a big share of a limit (kJ, f, c), or takes him over. Then add one short line, e.g. "That's about a sixth of your fat for today."

Other server calls: `k8.log_food(words, amount, qty, meal, at, food_id)`, `k8.remove_entry(entry id)`. Nicknames are in `k8.food_alias`, voice entries in `k8.voice_log`, and the diary copy taken before this was built in `k8.user_data_backup`. Schema `k8` can't be reached from the web, only through the connector.

### By hand (only if the fast way is down)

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

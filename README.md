# NutriSwap

Mess food-waste tool with nutrition-equivalent swaps at the same budget. Built for college messes and canteens: the kitchen cooks to a real headcount, and students get a cheaper or healthier equivalent dish for the same money.

## What it is (MVP)

- Core planner: weekly plan, same-group swap screen (same or lower price, higher score), before/after report, pilot taste-and-waste tracking, feedback with QR.
- Student interface: today's menu, "will you eat" replies per meal, skip counter, feedback.
- Mess (cook/manager) copy: max-price view of the same planner for the kitchen side.
- Voice: optional voice-assistant demo of the planner (not part of v1).
- Canteen: prototype only — menu, order, bill, admin recipes and feedback.

## How to run

No build step, no install. Serve the folder with any static server and open it:

```
python3 -m http.server 8000
```

Then open http://localhost:8000/ and pick a module. Each module also runs on its own (open its folder).

## Folder map

- core/ — main planner (plan, swaps, report, pilot, feedback)
- voice/ — voice-assistant demo copy
- mess/ — cook/manager copy
- student/ — student interface + database setup SQL
- canteen/ — canteen prototype (menu, order, bill, admin)

## What was cut for the MVP, and why

- Community Recipe Bank tab (all four main modules): a browsing showcase, not needed for the headcount + swap job. The 54-dish bank itself stays — the swap engine reads it.
- Payments: none, by design. Skip credit is a counter only; the mess sets its own rate.
- Native apps, corporate canteen, menu voting: out of v1 scope.
- Canteen order/bill flow: kept as prototype-only, pay at the counter.

## Honest limits

- All dish scores are modelled from protein, iron and fibre — not measured.
- No backend yet. Cloud sync is off: the app stores everything on the device until a database project is wired in (see student/supabase-student-setup.sql for the tables).
- The code was written with the help of AI tools.
- This is a prototype for a pilot, not a finished product.

# Products — what is in them

Offline reference for every gel, drink, electrolyte and supplement the athlete names. **When he mentions a
product that is not here, look it up and add it before using it in a plan.** Values are per unit as
sold, from the maker's label or a retailer's copy of it, looked up 2026-10-04. Check the packet if
a number matters.

## Gels

| Product | Unit | Carbs | Sodium | Caffeine | Notes |
|---|---|---|---|---|---|
| **Enervit Tadej Secret Gel, Mango** | 1 gel, 60 ml | **40 g** | **0 mg** | 0 mg | 160 kcal. Maltodextrin + fructose, 2:1. Same macros in every flavour; the Cola one has caffeine |
| **Maurten Gel 160** | 1 gel, 65 g | **40 g** | **~30 mg** | 0 mg | 160 kcal. Glucose:fructose 1:0.8. Caffeinated version is a different product (Gel 100 Caf 100) |

**None of the gels carries meaningful sodium.** All sodium comes from the products below or from food.

## Drink mixes

| Product | Unit | Carbs | Sodium | Other | Mix with |
|---|---|---|---|---|---|
| **Mortal Hydration SALTY** | 1 packet, 13 g | 10 g (8 g sugar) | **920 mg** | ~150 mg K, ~20 mg Mg, ~20 mg Ca | ~650 ml (22 oz) |
| **Mortal Hydration (regular)** | 1 packet, 13 g | 10 g (8 g sugar) | **450-460 mg** | ~150 mg K, ~20 mg Mg, ~20 mg Ca | 650-770 ml (22-26 oz) |
| **Tailwind Endurance Fuel** (aid tables) | 1 scoop, 27 g | **25 g** | **303 mg** | 90 mg K, 14 mg Mg, 27 mg Ca | 1-2 scoops per 710 ml (24 oz) |

**Packets look alike.** Salty and regular differ 2x on sodium. Check the word SALTY on the packet.

**Tailwind at an aid station** is mixed by the volunteers, so the strength is unknown. 200 ml of it
is **~7-14 g carbs and ~85-170 mg sodium** depending on whether they mixed 1 or 2 scoops per 24 oz.

## Electrolyte tablets

| Product | Unit | Sodium | Other | Caffeine | Notes |
|---|---|---|---|---|---|
| **SaltStick FastChews** | 1 chew | **50 mg** | 15 mg K, 5 mg Ca, 3 mg Mg, 1 g sugar | 0 mg (Citrus Burst and Tropical Twist: 7.5 mg) | Chewed, no water needed. Label dose is 2 every 30 min |
| **Nuun Sport** | 1 tablet | **300 mg** | 150 mg K, 25 mg Mg, 13 mg Ca, 1 g sugar | 0 mg | Dissolve in ~500 ml (16 oz) |
| **Nuun Sport + Caffeine** | 1 tablet | **300 mg** | as Nuun Sport | **40 mg** | Dissolve in ~500 ml. Counts toward the caffeine limit |

## Skin and tape

| Product | What it is | Notes |
|---|---|---|
| **Torbot Solvent with N-Hexane** | Clear hydrocarbon liquid, sold in an 8 oz screw-top can. Medical adhesive remover | Bought to take Leukotape off after the race. Hexane is non-polar, so it dissolves petrolatum (Aquaphor) far better than alcohol does, and it evaporates fast. **Flammable.** Dries the skin out; keep it off broken skin and drained blisters. Let it evaporate fully before Skin-Tac or tape |

## Meds

| Product | Unit | Dose | Notes |
|---|---|---|---|
| **Pepcid AC Maximum Strength** | 1 tablet, famotidine 20 mg | 1 tablet with water, not chewed. **Max 2 in 24 h** | Acid reducer for heartburn. To prevent, take 10-60 min before the food that causes it. Does not help a stomach that has stopped emptying |

## Sleep and recovery

| Product | Unit | Carbs | Caffeine | What is actually in it |
|---|---|---|---|---|
| **Formulas Dream Shot** (original) | 1 shot, 2 fl oz | **17 g (16 g sugar)**, 75 kcal | 0 mg | Glycine **3000 mg**, L-theanine **200 mg**, Magtein magnesium L-threonate **1000 mg** (= **72 mg elemental Mg**), ashwagandha extract **100 mg**, PeptiSleep brown-rice hydrolysate **250 mg**, CherryPURE tart cherry juice 2 fl oz. Also B6 25 mg, potassium 223 mg. **No melatonin** |
| **Formulas Dream Shot, No Sugar** | 1 shot, 2 fl oz | **5 g (0 g sugar)**, 20 kcal | 0 mg | Same six actives at the same doses. Fermented Reb-M instead of the sugar |

**First taken 2026-12-27, before bed** (`log/2026-12-27.md`). **Which version he has is not recorded**
— it is the only thing that matters nutritionally, and the two differ by 16 g of sugar. Check the
bottle.

**Three things worth knowing before this gets read as a plan input:**

- **It has no melatonin and no sedative.** The actives are a magnesium salt, two amino acids
  (glycine, theanine), an adaptogen and a milk-peptide analogue. **That makes it low-risk to take
  nightly**, unlike melatonin, which is the thing most sleep products lean on.
- **It is not a substitute for the thing the data says is costing him sleep.** The worst nights of
  this window track alcohol and a late hot tub, not a missing supplement — see
  [`log/2026-12-22.md`](../log/2026-12-22.md) and § `alcohol_units` in
  [`rules/logging.md`](logging.md). **A 3 g glycine shot will not out-run 3 drinks.**
- **B6 at 25 mg is ~1500% of the RDA.** Harmless at one shot. Worth noticing only if he ends up
  stacking it with a multivitamin every night for months; chronic high-dose B6 is the one ingredient
  here with a known ceiling.

**It is a data point, not a confound to control for.** `rules/logging.md` has no field for it and
does not need one yet — if he takes it regularly, `sleep_context` is where it goes, the way alcohol
and the hot tub do.

## Sodium equivalents — ~900 mg, one SALTY packet

| To get ~900 mg | Practical? |
|---|---|
| 1 Mortal SALTY | Yes — the default |
| 2 Mortal regular | Yes, but double the sugar and the mixing water |
| 3 Nuun Sport | Only if you drink ~1.5 L to dissolve them. Better as part of the dose |
| 18 SaltStick FastChews | No. Use them to top up between stops, ~100 mg per pair |
| Salty food off the table | Yes, but the amount is a guess. Count it as a top-up, not the dose |

## Sources

- [Enervit Tadej Secret Gel — The Feed](https://thefeed.com/products/enervit-tadej-secret-gel)
- [Maurten Gel 160 — Maurten](https://www.maurten.com/products/gel-160-us-ca) ·
  [REI listing](https://www.rei.com/product/C02288/maurten-gel-160)
- [Mortal Hydration — The Feed](https://thefeed.com/products/mortal-hydration) ·
  [The Feed: flavours and functions](https://thefeed.com/insider/mortal-hydration-flavors-and-functions)
- [Tailwind Endurance Fuel — Tailwind](https://tailwindnutrition.com/products/endurance-fuel) ·
  [The Feed](https://thefeed.com/products/tailwind-endurance-fuel)
- [SaltStick FastChews — The Feed](https://thefeed.com/products/saltstick-fastchews)
- [Torbot Solvent with N-Hexane — Exmed](https://www.exmed.net/torbot-solvent-with-n-hexane-adhesive-remover)
- [Pepcid AC Maximum Strength — DailyMed label](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=2854047f-c5c4-43c3-8ef2-5c0a84a307f2)
- [Nuun Sport — Nuun](https://nuunlife.com/products/nuun-sport) ·
  [Nuun Sport + Caffeine — Nuun](https://nuunlife.com/products/nuun-sport-caffeine-1)
- [Formulas Dream Shot — The Feed](https://thefeed.com/products/formulas-dream-shot) ·
  [Open Food Facts label scan](https://us.openfoodfacts.org/product/0850072390567/dream-shot-formulas)
  (looked up 2026-12-27, not 2026-10-04 like the rest of this file)

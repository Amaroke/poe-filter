# poe-filter

A quiet endgame loot filter for Path of Exile 2, built on the strictest level of [NeverSink's filter](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2), Uber Plus Strict.

## Install

1. Download [poe-filter.filter](poe-filter.filter).
2. Put it in `Documents\My Games\Path of Exile 2`.
3. In the game, open Options, then select the filter in the item filter list.

## What changes from NeverSink

**Hidden**

- Uncut Skill and Spirit Gems below level 20, and Uncut Support Gems
- Essences, runes, idols and lineage gems of NeverSink's tier C, on top of the lower ones, except those listed below
- Unidentified gear below tier 5, and tier 5 gear outside of 64 chosen bases, rare or magic
- Rare belts, except unidentified ones of tier 5, and the less useful amulets and rings. Special bases stay visible
- Uniques whose base has no unique worth 2 Chaos Orbs, from the poe.ninja prices of 2026-12-31
- Normal bases to craft, which NeverSink now leaves off at this level
- Trial keys: Inscribed Ultimatum, Djinn Barya and the Test Baryas

**Shown**

- Regal Orb, Exalted Orb, Blacksmith's Whetstone, Armourer's Scrap and Arcanist's Etcher
- Low tier essences worth 5 Exalted Orbs or more, from the poe.ninja prices of 2026-12-31: Essence of Command, Haste and the Body, Lesser Essence of Abrasion, Haste, Opulence and Ruin
- Low tier runes above the same price: Iron, Body, Robust, Glacial, Rebirth, Resolve and Charging Rune, Lesser Iron, Body and Robust Rune, Greater Robust Rune
- Uniques on Silk Robe, Moulded Mitts and Prismatic Ring
- Gold from 500, instead of 2000

**Sounds**

| Volume | Items |
| --- | --- |
| 300 | The best currency, such as Mirror of Kalandra and Divine Orb, the best uniques and fragments, level 20 Uncut Gems |
| 200 | Chaos Orb, Orb of Chance, tier A currency, exceptional items, special waystones |
| 125 | Tier B currency |
| 100 | Vaal Orb, rare gear, tablets |
| 75 | Tier C currency, such as Gemcutter's Prism, and Blacksmith's Whetstone |
| 50 | Magic gear, rare jewels, Verisium |
| 40 | Exalted Orb, Regal Orb, Orb of Alchemy, Armourer's Scrap, Arcanist's Etcher, the low tier essences and runes shown |
| 0 | Tier 15 waystones |

## Updates

The file is generated from the latest NeverSink version by the `/amapoe:poe-filter` command of [poe-skills](https://github.com/Amaroke/poe-skills).

## Credits

- [NeverSink](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2) for the filter, MIT license
- The choice of gear and jewellery bases follows the Uber-Strict filter of fubgun

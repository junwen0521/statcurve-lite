# StatCurve Lite — Free Browser RPG Stat Curve, Armor/Crit DPS & TTK Balance Simulator

**▶ Try the free live demo:** https://junwen0521.github.io/statcurve-lite/

**🛒 Get StatCurve Pro ($7.99):** https://wuyoung.gumroad.com/l/statcurve-pro

[![StatCurve Pro Demo](demo.gif)](https://junwen0521.github.io/statcurve-lite/)

**StatCurve Lite** is a free, single-file browser tool for tuning **RPG stat scaling curves**, modeling **armor, penetration, crit and elemental resist**, and checking **DPS, Effective HP (EHP) and Time-to-Kill (TTK)** between player and enemy across levels. Everything runs **locally in your browser** — no install, no account, no uploads.

## What you can do in the free demo

- Design **6 curve modes**: `Linear`, `Quadratic`, `Exponential`, `Logarithmic`, `LogisticS` (S-Curve) and `PiecewiseTable` (interpolated keyframes), with base value, growth, exponent, caps, integer rounding and min floor
- Explore **3 live charts**: Multi-Stat Growth Curves, EHP & TTK vs Enemy, and DPS vs Armor Breakpoint Curve
- Pick from **3 armor formulas** — Hyperbolic `DEF / (DEF + K)`, Flat Subtraction `ATK - DEF`, and Percent Capped `DEF / K` — with flat/percent armor penetration, max mitigation and min damage floor
- Run the **Interactive Combat Duel Calculator** with crit chance, crit multiplier, attacks per second, EHP and TTK, plus **Balance Audit Warnings** (`OVERFLOW_RISK`, `ARMOR_WALL`, `TTK_SPIKE`, `ONE_SHOT_PLAYER`, `ONE_SHOT_ENEMY`, `TTK_CLIFF`)
- Test **buffs and modifiers** live: `Flat`, `PercentAdd`, `PercentMult` and `Override`, with stacks, durations and time ticking
- Browse the **Level Progression Table** and preview/copy the **Unity StatCurvePro JSON** export
- Start from the built-in **JRPG Hero vs Boss** preset (levels capped at **Lv 1–20** in Lite)

## Lite vs. StatCurve Pro

| Feature | Lite (free) | StatCurve Pro |
| --- | --- | --- |
| 6 curve modes (Linear, Quadratic, Exponential, Logarithmic, LogisticS, PiecewiseTable) | ✅ | ✅ |
| Growth, EHP/TTK and DPS-vs-Armor charts | ✅ | ✅ |
| 3 armor formulas, armor penetration, crit, elemental resist | ✅ | ✅ |
| Duel calculator, EHP/DPS/TTK and Balance Audit Warnings | ✅ | ✅ |
| Buff / modifier sandbox (Flat, PercentAdd, PercentMult, Override) | ✅ | ✅ |
| Level range | Lv 1–20 | Lv 1–100+ |
| Game presets | 1 (JRPG Hero vs Boss) | All 5 (JRPG, Roguelike Survivor, ARPG Endgame, Tactical RPG, Idle Prestige) |
| Unity StatCurvePro JSON export | ✅ | ✅ |
| CSV Level Table, C# Factory Snippet and Godot `.tres` exports | ❌ | ✅ |
| 100% offline HTML5 Pro Studio | ❌ | ✅ |
| Unity 2022.3 LTS+ / Unity 6 C# runtime (StatCurveMath, StatBlock modifiers, CombatFormulaEvaluator, StatCurveAsset ScriptableObject, JSON/CSV serializer) | ❌ | ✅ |
| Unity Editor *Balance Studio* window and custom Inspector with Lv 1–100 preview | ❌ | ✅ |

**[Get StatCurve Pro on Gumroad — $7.99](https://wuyoung.gumroad.com/l/statcurve-pro)**

StatCurve Pro is also coming to the **Unity Asset Store**.

## Links

- Live demo: https://junwen0521.github.io/statcurve-lite/
- StatCurve Pro on Gumroad: https://wuyoung.gumroad.com/l/statcurve-pro
- Unity Asset Store: coming soon
- Author: Zhang Jun Wen — https://junwen0521.itch.io/

## Keywords

RPG stat curve, stat scaling, level progression, armor formula, damage mitigation, crit DPS, effective HP, time to kill, TTK, combat balance, Unity, indie game development

# Changelog

## Unreleased

- Holy Raid Heal prioritises Bandalar players with both Roots and Heaven's Wrath and dispels Council Moonfire. Both dispel modes reserve Arcane Bloom, Anara's Marks and Fires, and Mycosis for coordinated removal. Automatic disease cleansing uses one-shot Cure Disease.

- Holy Raid Heal now tries Mending and Prayer of Healing before ordinary Flash Heal during widespread injury while nobody is critical. The Greater Heal default drops from 60% to 50%, giving Flash Heal priority for spot healing.

- Holy Raid Heal adds **Divine Grace — Tanks Only**, enabled by default. Turn it off to allow a critical ally to receive Divine Grace when no tank qualifies.

- Removed plain Heal and its HP setting from Holy Raid Heal. Greater Heal remains the stationary direct-heal fallback when Flash Heal is unavailable.
- Holy Raid Heal gives listed cleanses priority over ordinary Flash Heal when the raid is above the emergency threshold. Dungeon Heal also checks listed cleanses before routine healing while moving when no member in range is critical.

- Holy Raid Heal prefers the assigned Fear Ward tank for Prayer of Mending within 40 yards, including when Fear Ward is off. Without an eligible assignment, Mending uses its automatic targeting.

- Holy Raid Heal can now wand its selected enemy as its last action, using the same One Button Assist binding as Dungeon Heal.

- Holy Raid Heal adds default-on experimental Greater Heal cancellation when the Priest and the focused ally have both recovered to at least 95% actual health.

- Holy Raid Heal adds an optional tank assignment for Fear Ward. It saves the cast when the assigned tank already has any Priest's Ward or is out of range.

- Holy Raid Heal can apply a missing Renew to an isolated, noncritical patient before starting a routine Greater Heal.

- Check the active Prayer of Shadow Protection aura by spell ID before rebuffing in all Priest profiles.

- Added Priest Holy Raid Heal for level 60, with a 16/35/0 build, Prayer of Mending on cooldown, ally Flash Heal for Holy Binding, and Renew for injured raid members. Widespread damage enables Prayer of Healing and changes Mending target priority. Inner Focus can prepare Prayer of Healing or Greater Heal.
- Raid Heal shields emergencies, Bandalar's Heaven's Wrath targets and Anara's Lunar or Umbral Mark carriers. All three rules respect every Priest's Shield and Weakened Soul.

- Raid Heal maintains learned buffs between pulls and can maintain tank Fear Ward when enabled. Friendly dispels default to listed effects, including four Hyjal mechanics. A separate switch permits broader cleansing. Automatic Dispel Magic skips carriers of Anara's Marks and Fires in either mode.

- Shadow Word: Pain and Devouring Plague use a refresh window below two seconds. Shadow Dungeon DPS can cast Devouring Plague with either AoE setting.

- Dungeon Heal can recast Prayer of Mending on cooldown. Inner Focus prepares a qualifying Prayer of Healing or Greater Heal.

- Automatic Holy Nova checks nearby idle enemies and visible crowd control in Solo Levelling and Dungeon Heal.

- Dungeon Heal cleanses listed magic debuffs on tanks before other allies.

- All three Priest profiles now limit automatic friendly cleansing to listed crowd control and dangerous dungeon diseases. Routine slows are manual.

- Solo Levelling and Shadow Dungeon DPS now have the same default-on **Automatic dispels** switch as Dungeon Heal.

- Added a default-on **Use time-to-die estimates** setting to all three Priest profiles. Turning it off bypasses every enemy lifetime check.

- Added optional mouseover wand shots for hostile totems in all three Priest profiles. They use the Mind Vision mouseover binding and take priority over healing and damage when the wand is idle.

- Solo Levelling and Shadow Dungeon DPS skip hovered totems for Shadow Word: Pain and Shadow Word: Death.

- Selected-target wand fallback is enabled by default in all three Priest profiles and runs after eligible spells. Solo and Dungeon Heal keep their wand filler preference. Dungeon Heal's fallback works with mana-spending damage off when the party meets its group-health threshold.

- Added minimum target life sliders for Shadow Word: Pain in all three Priest profiles and Devouring Plague in Solo Levelling and Shadow Dungeon DPS. Pain defaults to 9 seconds and Plague to 0. Solo pulling with Pain still tags immediately.

- Dungeon Heal reserves Divine Grace for detected tanks while moving or stationary.

- Dungeon Heal can execute its selected enemy with Shadow Word: Death during optional damage. The remaining-health input defaults to 300 HP. Emergency Shadowform cancellation now checks for an injured member within 40 yards.

- Dungeon Heal adds two default-on controls. **Automatic dispels** controls friendly cleanses and enemy magic purges. **Use Lesser Heal** controls every automatic Lesser Heal cast, including emergency and mouseover healing.

- Unified dungeon healing in **Priest Dungeon Heal** for levels 1-60. Routine Heal starts below 80%, Penance 75%, Greater Heal 65%, Flash Heal 45%, and moving rescue Renew 70%. Tank upkeep uses the reported tank role automatically.
- Dungeon healing now shields non-tanks below an adjustable 80% in combat. Routine Shield precedes routine single-target heals, including Penance, Flash Heal and Greater Heal. The separate 35% emergency Shield can still interrupt a cast.
- Solo Levelling and Shadow Dungeon DPS now allow Devouring Plague on elementals and mechanicals.
- Dungeon Heal refreshes Fortitude, Divine Spirit and optional Shadow Protection only out of combat, including their party-wide Prayers. In combat, it can refresh Inner Fire and optional tank Fear Ward when mana meets the conservation floor. Fear Ward also requires a healthy group. Enemy magic purge is enabled by default during quiet combat.
- The five-player healer build now documents 2/2 Twilight Focus and Holy Nova in the 21/30/0 Penance and Soul Warding build.
- Solo levelling and Shadow dungeon DPS check mouseover Shadow Word: Death before selected-target Death and other damage. Both use the existing execute and personal-health limits. Dungeon mouseover Death shares the AoE and mouseover controls with Pain.
- All three Priest profiles cleanse friendly magic with Dispel Magic and disease with Abolish Disease or Cure Disease. Dungeon healing handles emergency rescues first.
- Solo mouseover Pain, healer Pain/Smite and new wand attacks, and Shadow's targeting checks recognize crowd control from any caster, including Fear and Seduction.
- Dungeon healing checks current HP within 40 yards before optional damage. Pain and Smite each preserve the configured mana reserve after the cast.
- All three Priest profiles use a group Prayer between pulls when its reported mana cost is lower than buffing the eligible members individually. Singles handle ties and individual top-ups. Solo levelling and Shadow dungeon DPS also gain optional Shadow Protection, off by default.
- Shadow dungeon DPS can attack a manually selected enemy already in combat before you have threat or it targets a party member. Mouseover Pain retains its party-engagement check.

## 1.2.0 — 2026-11-21

### Dungeon healing

- Missing tank Renew takes priority over routine Heal and Lesser Heal.
- **Holy Binding talented** defaults on. When both you and an ally need Flash Heal, the rotation can heal both with an ally-targeted cast. During an emergency it prefers the ally only if their effective health percentage is at or below yours. Turn this setting off if you lack the talent.
- Prayer of Healing and Flash Heal remain available below the mana-conservation floor when affordable. Prayer checks the priest first as its centre and can use Inner Focus.
- Automatic Holy Nova defaults on for priests who know it. While moving, it precedes Renew when enough nearby members are injured. At low mana, urgent group Nova, moving tank Shield and Renew on a substantially injured tank remain available.

### Shadow dungeon DPS

- Shadow Word: Death takes first damage priority at **300 remaining enemy HP or less** by default. The optional Early Demise setting also allows it below 20% enemy health. Both require the priest to be above 50% health and meet the configured personal minimum.
- Otherwise, an available Mind Blast opens after engagement when the cast can finish. Mind Blast stays eligible at high threat, with Fade available for threat relief.
- Missing DoTs no longer depend on an estimate of enemy lifetime. Mouseover Pain no longer requires 30% mana. Vampiric Embrace follows the higher-priority damage spells.

### Solo levelling

- Routine self and party healing tries Heal, then Lesser Heal, then Flash Heal. Emergency Flash Heal keeps its priority.
- Mind Flay uses the normal spell range check, removing the fixed 20-yard cutoff.

## 1.1.0 — 2026-11-19

- Added a level 60 Shadow dungeon DPS profile and a 13/0/38 talent build for five-player groups. Mouseover Pain defaults on, Silence defaults to manual, and Shadow Word: Death uses the priest's own health with a default cutoff above 50%.
- Dungeon healing now uses Penance up to 40 yards on allies. Emergency Inner Focus considers incoming heals and range. Prayer of Healing targets the priest, counts nearby injured members and can use an active Inner Focus below the mana floor.
- Documented the agreed 21/30/0 starter dungeon-healing build, current priority limitations and five in-game checks.
- Mouseover Pain in the levelling profile now requires combat, preventing automatic out-of-combat hover pulls. Current-target Pain is unchanged.
- Added a default-On emergency Flash Heal interruption toggle to the levelling and dungeon-healing profiles. Turn it off to protect existing Heal and Lesser Heal casts from emergency Flash Heal.
- Added explicit stationary checks to levelling Mind Blast, offensive Penance, Mind Flay and Smite, the healer's optional Smite, and opener Inner Focus preparation. Instant spells retain their existing movement rules.
- Added Skip Mind Blast and a minimum enemy-health percentage for Mind Blast in the levelling profile. Both also gate opener Inner Focus preparation; defaults preserve existing behaviour.
- Levelling and dungeon-healing health thresholds and group-heal counts now account for reported incoming healing.

## 1.0.0 — 2026-11-16

First release.

- Priest levelling for levels 1–60, with Shadowform damage, healing support and configurable Shadow Word: Death limits.
- Priest dungeon healing for levels 1–60, with per-spell health thresholds, tank upkeep, mana controls and optional damage.
- Optional wand filler through a custom One Button Assist macro; disabled by default.

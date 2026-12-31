# Changelog

## Unreleased

- **Endgame Shadow** now uses the CDs toggle for Inner Focus and Eye of the Beast on any engaged enemy. Removed the boss-only checkbox. Keep CDs off on trash to save cooldowns. A blocked Inner Focus suggestion can now retry without waiting 1.5 seconds.
- All six Priest profiles now default to idle wand shots. Equip a wand and bind **Shoot**. Solo defaults to **Fallback only**. The other profiles enable **Allow wand fallback**. Smite and Mind Flay keep their priority.
- Restored **Priest - Levelling - Dungeon Heal** for five-player healing across builds. Includes early Lesser Heal, independent Penance and Mending support, shared dungeon dispels and optional damage. Automatic tank selection and native Shoot replace the old tank picker and wand macro.
- Levelling Dungeon defaults to Flash Heal below 50%, Penance below 75%, Greater Heal below 65%, moving rescue Renew below 70% and routine tank Shield below 75%. Holy Binding is opt-in with its own 65% cutoff. Stationary Renew between pulls is on independently of routine party Renew. Emergency heals can interrupt Smite.
- Grouped all six Priest selector names under **Levelling**, **Endgame** and **Raid**. Level ranges, versions and the raid talent split appear in the descriptions. Filenames now match the selector names. The levelling dungeon filename was already correct. Settings and rotation logic are unchanged.

### Priest healers — 30 December 2026

- **Holy Dungeon v2.2** can apply a missing Renew while stationary between pulls after direct heals. The patient must be below both the Heal and role cutoffs. Routine party Renew and the mana floor still apply. Combat priorities, shields, interruption rules and healing thresholds are unchanged from v2.1.
- **Holy Raid v5.3** adds Mistrot (1293928) to urgent Magic and restores Lunar Cascade (1283850) to routine Magic. Bandalar's Roots plus Heaven's Wrath retains first dispel priority. Dreadful Screech, Lucent Beam, Fel Kindling and Wither remain urgent. Council Moonfire remains off by default. Raid healing priorities and defaults are unchanged from v5.2.
- **All three healers** protect both Primal Attraction carriers from automatic Magic removal, preserving allied crowd control. Disease protection checks the active Mycosis aura (1258971). Discipline Dungeon changes only in its generated dispel lists.
- Restored generation markers in both Holy profiles. Shared dispel generation now preserves the Council checkbox and Soul Rip safeguards and emits only urgent and routine lists. Added an ID audit and regression tests.

### Earlier unreleased healer changes

- Added separate Holy Dungeon and Holy Raid profiles. Both use emergency instants below 35% and skip wand attacks, Holy Nova and Lesser Heal. Holy Dungeon keeps ordinary Heal and tank-first Mending. Holy Raid uses shared mana settings.
- Holy Raid checks stationary rescue Flash before group healing. Routine Greater Heal requires a tank below 65% with sufficient net missing HP. The rescue fallback remains available for other members if Flash is unavailable. Emergency instants can interrupt long casts. Focus recovery does not cancel Greater Heal.
- Holy Raid supports targeted healing on Ala'ro, shields Heaven's Wrath and Anara's Mark carriers, and checks for existing shields and Weakened Soul. The assigned tank has priority for Fear Ward and low-pressure Mending. Later Mending casts can prefer injured members during widespread damage.
- Friendly healer dispels use listed effects only. Priority dispels precede routine heals when pressure allows. Coordinate Arcane Bloom, Mark of Chaos, Anara's Marks and Fires, and Mycosis.
- Check the active Prayer of Shadow Protection aura by spell ID before rebuffing in all Priest profiles.

### Other unreleased changes

- Shadow Word: Pain and Devouring Plague use a refresh window below two seconds. Shadow Dungeon DPS can cast Devouring Plague with either AoE setting.

- Holy Dungeon Heal can recast Prayer of Mending on cooldown. Inner Focus prepares a qualifying Prayer of Healing or Greater Heal.

- Automatic Holy Nova checks nearby idle enemies and visible crowd control in Solo Levelling and Discipline Dungeon Heal.

- Dungeon Heal cleanses listed magic debuffs on tanks before other allies.

- Solo Levelling keeps a separate **Automatic dispels** switch and a limited friendly cleanse list.

- Solo Levelling and Discipline Dungeon Heal can turn off **Use time-to-die estimates** to bypass enemy lifetime checks.

- Discipline Dungeon can use Shoot on a hostile mouseover totem ahead of routine healing and damage when the wand is idle.

- Solo Levelling and Shadow Dungeon DPS skip hovered totems for Shadow Word: Pain and Shadow Word: Death.

- Discipline Dungeon enables selected-target wand fallback by default. It can fill idle time with mana-spending damage off. Levelling has its own Wand use menu.

- Discipline Dungeon Heal defaults to a nine-second minimum target life for Shadow Word: Pain. Solo pulling with Pain still tags immediately.

- Dungeon Heal reserves Divine Grace for detected tanks while moving or stationary.

- Dungeon Heal can execute its selected enemy with Shadow Word: Death during optional damage. The remaining-health input defaults to 300 HP. Emergency Shadowform cancellation now checks for an injured member within 40 yards.

- Discipline Dungeon Heal uses **Automatic dispels** for friendly cleanses and enemy magic purges. Lesser Heal remains an early levelling fallback.

- Retained **Priest - Endgame - Discipline Heal** with early-level fallbacks. Routine Heal starts below 70%, Penance 75%, Greater Heal 65%, Flash Heal 45%, and moving rescue Renew 70%. Tank upkeep uses the reported tank role automatically.
- Dungeon healing now shields non-tanks below an adjustable 80% in combat. Routine Shield precedes routine single-target heals, including Penance, Flash Heal and Greater Heal. The separate 35% emergency Shield can still interrupt a cast.
- Solo Levelling and Shadow Dungeon DPS now allow Devouring Plague on elementals and mechanicals.
- Dungeon Heal refreshes Fortitude, Divine Spirit and optional Shadow Protection only out of combat, including their party-wide Prayers. In combat, it can refresh Inner Fire and optional tank Fear Ward when mana meets the conservation floor. Fear Ward also requires a healthy group. Enemy magic purge is enabled by default during quiet combat.
- The five-player healer build now documents 2/2 Twilight Focus and Holy Nova in the 21/30/0 Penance and Soul Warding build.
- Solo levelling and Shadow dungeon DPS check mouseover Shadow Word: Death before selected-target Death and other damage. Both use the existing execute and personal-health limits. Dungeon mouseover Death shares the AoE and mouseover controls with Pain.
- Dungeon healers try Abolish Disease before Cure Disease. Holy Raid uses Cure Disease alone.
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

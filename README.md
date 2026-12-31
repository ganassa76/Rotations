# Forever Priest rotations

Custom Priest rotations for **WoW Forever, levels 1–60**.

| Rotation | Purpose |
| --- | --- |
| Priest - Levelling - Solo (`priest-levelling-solo.yaml`) | Levels 1-60. Solo damage and healing support. |
| Priest - Levelling - Dungeon Heal (`priest-levelling-dungeon-heal.yaml`) | Levels 1-60. Five-player dungeon healing for any build. |
| Priest - Endgame - Discipline Heal (`priest-endgame-discipline-heal.yaml`) | Level 60 dungeon healing with Penance and Soul Warding. |
| Priest - Endgame - Holy Heal (`priest-endgame-holy-heal.yaml`) | v2.2 for level 60 five-player groups. Tank-first Mending and healing between pulls. |
| Priest Shadow DPS - Forever v7.5 (`priest-endgame-shadow-dps.yaml`) | Level 60 dungeons and 10- or 20-player raids. Manual pull, optional Focus before Flay and fast multidotting. |
| Priest - Raid - Holy Heal (`priest-raid-holy-heal.yaml`) | v5.3 for level 60 Holy in 10- and 20-player raids. Includes encounter-specific shields and dispels. |

## Setup

1. Use an existing Forever setup with its shared rotation data.
2. Copy the desired YAML files into `<application folder>/forever/custom/` or `<application folder>/forever/`.
3. If upgrading a manual installation, remove the older copy of each renamed profile to avoid duplicate entries.
4. Select the profile again and review its settings and bindings before combat.

These profiles are for Forever, not retail. Spell rank selection is automatic.

## Custom settings

The tables list this release's defaults and adjustment ranges. Saved settings can
retain older values. Health percentages refer to the intended recipient unless
the setting says otherwise. Raising a healing threshold makes that heal eligible
earlier; lowering it waits for more injury. Eligibility does not guarantee a cast:
earlier priorities, movement, spell availability, range and bindings still matter.
The defaults are starting points, not promises of optimal mana use.

Healing thresholds use **effective health** for direct heals, Renew, Prayer of
Mending and group-heal injured-member counts:

`effective health% = current health% - healing-absorb% + incoming-healing%`

For example, 60% current health plus a reported incoming heal worth 30% is 90%
effective health, so a heal set below 75% is skipped. This relies on the incoming
healing reported by the client. Prediction checks alone do not cancel a cast or
remove a queued heal; emergency interruption rules are separate. Emergency
Shield still checks current health, and both Holy profiles also require low
effective health. Fear, form/support triggers, damage gates and Death's
survival checks still use current health.

The levelling and healing profiles compare mana costs before buffing the group between pulls.
For each buff, they count living members within 30 yards, including you, who
lack both the single buff and its Prayer from any priest. Camp Benefits counts
as Fortitude coverage. With **Maintain party buffs** on, the priest casts the
Prayer on themselves if it is ready, at least two people need it, and it costs
less mana than the single casts combined. A tie favors singles. Bind each
learned Prayer for self-casting and carry its reagent if your build requires one.

### Priest - Levelling - Solo

Leave Shadowform manually to heal. Once learned, Mind Flay can fill before
Shadowform. Without it, offensive Penance and Smite remain available outside
form. A stationary pull tries Mind Blast first, with Inner Focus when available
and CDs enabled. Moving or choosing instant tagging puts Pain first.

**Keep a plain Inner Focus binding for Solo.** The endgame macro below blocks
Focus before combat. Solo can keep requesting it ahead of Blast. If you share
that macro binding, switch CDs off for the Solo pull or use instant tagging.

Solo waits two seconds after a successful Pain through either binding, even
with AoE on. Mouseover Pain and Death need AoE, combat, a group targeting or
threat signal and the matching mouseover bindings. Once you are in combat,
selecting an idle enemy can start a new pull. Both damage profiles check
specific control effects. Neither profile checks Blind or Gouge before
attacking a selected or hovered enemy.

Emergency Shield can interrupt a channel. Flash Heal, Heal and Lesser Heal
require standing still outside Shadowform. If you cannot rescue an ally, Solo can resume
damage or re-enter form while they are still critical. Pause for manual
healing or use the dungeon healer when responsible for the group.

| Setting | Default | Behaviour |
| --- | --- | --- |
| Wand use | Fallback only | Equip a wand and bind Shoot. The default shoots only when no spell qualifies. Conserve mana also shoots below 35% mana or with at most three seconds left on a non-boss. Without a positive estimate it uses 15% enemy HP for finishing. |
| Prefer instant Pain on pull | Off | Use for tagging instead of a stationary Mind Blast opener. |
| Mouseover Pain in AoE | On | Turn off to isolate selected-target Pain while keeping mouseover Death available. Verify the mouseover binding actually hits the hovered enemy. |
| Allow Plague outside Shadowform | Off | Requires at least 50% mana outside form. |
| Use time-to-die estimates | On | In combat, allow Pain at nine seconds and Plague at twelve. Nonpositive estimates require 50% target HP. Selected-target Pain bypasses the cutoff on pull. |
| Enemy health limit (HP) | 300 | Death checks the hovered enemy in AoE first, then the selected enemy. Requires 70% priest HP. Set to zero to disable. |
| Shield at high threat | On | Routine Shield requires threat level 2 or 3 and skips finishing targets. Emergency and low-health moving shields remain independent. |
| Emergency health percent | 35% | Prioritize self and party rescues. |
| Emergency Flash Heal interrupts slow heals | On | Allows emergency Flash Heal to replace Heal or Lesser Heal. |
| Self and party direct heal health percent | 50% | Also governs party Renew and the moving self-shield. |
| Self Renew and between-pull recovery health percent | 70% | Self Renew in combat, recovery outside combat and automatic Shadowform re-entry. |
| Emergency Psychic Scream | Off | Requires emergency health and two engaged enemies within eight yards. Keep AoE on for this option. With AoE off the enemy count is capped at one. |
| Automatic Holy Nova | Off | Moving outside form with AoE enabled, two nearby engaged enemies and no detected nearby idle enemies or visible listed control effects. |
| Maintain party buffs | On | Fortitude and Divine Spirit between pulls. |
| Maintain Shadow Protection | Off | Include Shadow Protection between pulls. |
| Automatic dispels | On | See the shared dispel list below. |

Check **Wand use** after upgrading if your saved mode was Off.
Totem shots are manual. The separate below-20% Death
override and independent party and out-of-combat healing sliders have been retired.
See [Icy Veins' levelling rotation](https://www.icy-veins.com/wow-forever/shadow-priest-leveling)
for the reasoning behind finishing with a wand.

### Priest dungeon healing

Choose **Priest - Levelling - Dungeon Heal** when you are the healer
while levelling, including with a Shadow or hybrid build. **Priest - Levelling - Solo**
is the separate solo damage profile. At 60 you can keep using the general
healer or select **Priest - Endgame - Discipline Heal** for Penance and Soul Warding or
**Priest - Endgame - Holy Heal** for the dedicated Prayer of Mending rotation.

The filenames now match the selector names. Settings keys are unchanged. Check the selector
and saved values after switching talent groups or importing a renamed profile.
You can keep the boss targeted. Verify tank roles and healing bindings for
yourself and other members. Levelling Dungeon and Discipline have optional
mouseover healing. The two Holy profiles skip Holy Nova.

#### Levelling dungeon defaults

The healer uses learned spells and percentage thresholds at every level.
Penance, Mending and Holy Nova are independent. Unavailable spells fall
through to the next eligible action. There is no fixed minimum HP deficit. Check your healing
bindings after training. If using a Shadow build, leave Shadowform before
the pull until you confirm the in-form toggle works on your client.

| Situation | Starting behavior |
| --- | --- |
| Critical injury | Below 35%, emergency instants come first. Stationary rescues try Penance, Flash Heal, Heal or early Lesser Heal, then Greater Heal if needed. Renew can help when direct heals are unavailable. |
| Direct healing | Flash rescue below 50%, Penance below 75%, Greater Heal below 65%, Heal below 75%. Ready Penance gets priority over Flash in rescue range. Lesser Heal has its own 75% setting until any of Heal, Flash Heal or Greater Heal is learned. |
| Prayer of Mending | In combat with no critical patient, prefer a tank within 40 yards, then a non-tank below 80%. The maximum HP setting starts at 100%. Zero disables both paths. |
| Group healing | Prayer of Healing checks for three injured members below 70% within 40 yards while stationary. Holy Nova checks within 10 yards and requires AoE, the Nova toggle and the area safety checks. |
| Shield and Renew | Routine Shield below 75% for tanks and 40% for others, with current and effective HP checks. Stationary direct heals go first. Emergency Shield remains at 35%. Existing Shield or Weakened Soul from any priest blocks another. Tank Renew below 90%. Routine party Renew defaults off. |
| Movement | Eligible Holy Nova and routine shields precede moving rescue Renew below 70%. Optional moving top-ups start below 80%. Channels finish before queued actions. |
| Mana and damage | Below 30% mana, conserve routine upkeep. Shared health and mana consumables apply. Mana-spending damage defaults off. Allow wand fallback defaults on. Prefer wand filler defaults off and skips Smite when enabled. |
| Holy Binding | **Holy Binding talented** defaults off. Enable only if you have the passive. Below 65% effective HP on both you and an ally, prefer Flash Heal on the ally after Penance and before routine Greater Heal. Ordinary Flash rescue works without the talent. |
| Between pulls | **Renew between pulls** defaults on. After direct heals, apply your missing Renew while stationary below the 80% top-up cutoff, with at least 30% mana. This works independently of combat Renew. The same cutoff applies to optional moving top-ups. |
| Utility | Automatic dispels and enemy purge default on. Mouseover healing, tank Fear Ward and Shadow Protection default off. |

While stationary in combat, emergency Flash can interrupt Heal or Lesser
Heal with more than 1.5 seconds left. Emergency instants can interrupt
those casts, Greater Heal or Prayer of Healing with more than 0.3 seconds
left. A usable emergency rescue can interrupt Smite immediately when a
member within 40 yards is critical. Penance channels are protected.

After a respec, check the saved Holy Binding switch and Shield threshold.
The profile does not infer passive talents such as Soul Warding from
Penance or from your build. Adjust the tank Shield slider to suit your mana.

#### Holy dungeon defaults (v2.2)

The [six Stratholme runs](reference/holy-stratholme-2026-12-13/README.md)
inform the starting values. Holy Dungeon uses Healthstones and health potions
but skips automatic mana potions and mana-spending damage.

**When someone is critical**, emergency instants take priority below 35%
effective HP. Emergency Shield also requires current HP below 35%, no
Weakened Soul and no active Shield from any priest. While stationary, try
rescue Flash Heal next. If Flash is unavailable below 35%, Heal can bypass
its normal minimum. While moving, eligible routine shields precede rescue Renew.

**When the party is stable**, Prayer of Mending in combat prefers a tank
within 40 yards, then a non-tank below 80%. It waits while anyone in range
is below 35%. Prayer of Healing follows Mending. Direct heals use **net
missing HP**, calculated as missing HP plus healing absorbs minus incoming heals.

| Holy Dungeon setting | Default (range) | What it controls |
| --- | --- | --- |
| Allow wand fallback | On | Shoot after healing, utility and enemy purge. Critical injuries block new shots. |
| Rescue Flash Heal | 50% (35–90%) | Stationary rescue before Mending and routine heals. |
| Follow-up Flash Heal | 60% (0–75%) | From the rescue cutoff up to this limit, require 1,000 net missing HP. |
| Renewed tank Flash Heal | 70% (0–80%) | In combat, require your Renew and 1,000 net missing HP. Starts at the highest of 60% and the two Flash thresholds. |
| Holy Binding | 65% (0–90%) | Flash an injured ally when you both fall below the cutoff. Set to zero without the talent. |
| Greater Heal minimum | 2,200 HP (500–5,000) | Any player below 65% with this net deficit. Inner Focus uses the same injury check. |
| Heal cutoff and minimum | 70% (40–95%) and 1,200 HP (0–3,000) | Ordinary Heal needs both conditions, including between pulls. |
| Tank / non-tank Renew | 90% (50–100%) / 85% (0–100%) | Apply your missing Renew below the relevant cutoff. |
| Routine party Renew | On | Includes stationary top-ups between pulls. Combat tank maintenance and moving rescue are independent. |
| Moving rescue Renew | 70% (0–100%) | Remains available below the mana floor. |
| Tank / non-tank Shield | 50% / 40% (each 0–100%) | In combat, both current and effective HP must qualify. Stationary rescue Flash goes first. Emergency shields are separate. |
| Prayer of Healing and injured count | 70% (40–95%), 3 players (2–5) | While stationary with nobody critical, count injured players within 40 yards. Prefer yourself as the party target. |
| Automatic healing Inner Focus | On | In combat, prepare Prayer of Healing or Greater Heal when eligible. |
| Emergency Flash Heal interrupts Heal | On | In combat, rescue below 35% can interrupt ordinary Heal with more than 1.5 seconds left. |
| Conserve below mana | 30% (0–50%) | Limits routine Renew, shields and upkeep. Direct heals, Mending and Prayer of Healing stay available. |
| Holy Healthstone / Holy Health Potion | 40% / 25% (each 0–100%) | In combat, use an available item at or below the corresponding personal HP. |
| Automatic dispels / Prioritize important dispels | On / On | See [shared dispel rules](#shared-controls-and-bindings). |
| Purge enemy magic | On | Requires automatic dispels, an engaged enemy within 30 yards, everyone in healing range at 90% HP or higher and at least 60% mana after casting. |
| Automatic Fade | On | Use Fade under threat in combat when the party is outside the dispel pressure thresholds. |
| Maintain party buffs / Shadow Protection | On / Off | Buff between pulls. Enable Shadow Protection separately when useful. |
| Maintain tank Fear Ward | Off | Ward an unwarded tank within 30 yards. In combat, require at least 90% current HP across the nearby group and mana at or above the floor. |

**Between pulls**, direct heals come first. While stationary, routine Renew
can cover a player within 40 yards below both the Heal and role cutoffs if
your Renew is missing and mana meets the floor. At 65% of 3,000 HP, a
player missing 1,050 HP qualifies for Renew even though ordinary Heal needs
1,200. At 70% the stationary fallback stops with default settings.

In combat, an emergency instant can interrupt Heal, Greater Heal or Prayer
of Healing with more than 0.3 seconds left. The Flash interrupt switch
only affects ordinary Heal.

#### Discipline starting build at level 60

For level-60 five-player dungeons, use Method’s **Disc/Holy Penance & Soul
Warding** build, **21 Discipline / 30 Holy / 0 Shadow**.

| Discipline — 21 | Points | Holy — 30 | Points |
| --- | --- | --- | --- |
| Twin Disciplines | 5/5 | Improved Renew | 3/3 |
| Silent Resolve | 3/3 | Holy Specialization | 5/5 |
| Mental Strength | 3/5 | Divine Fury | 5/5 |
| Mental Agility | 1/3 | Inspiration | 3/3 |
| Inner Focus | 1/1 | Improved Healing | 3/3 |
| Improved Power Word: Shield | 3/3 | Holy Binding | 1/1 |
| Meditation | 3/3 | Litany of Light | 2/2 |
| Soul Warding | 1/1 | Spiritual Guidance | 5/5 |
| Penance | 1/1 | Twilight Focus | 2/2 |
| | | Holy Nova | 1/1 |

Twilight Focus reduces spell pushback. Holy Nova gives you an instant group heal
for stacked injuries, including while moving. For Prayer of Mending, select
**Priest - Endgame - Holy Heal**. Soul Warding still
respects the target's Weakened Soul lockout. Let useful Penance ticks finish, reserve Flash
Heal for speed, and alternate useful heals for Litany rather than adding casts
just for its refund. With Holy Binding, Flash Heal on another member also heals
you for 50% of the healing done.

**Discipline healing controls**

Discipline uses Lesser Heal only before Heal, Flash Heal or Greater Heal
is learned. This early fallback follows the Heal sliders, including for
emergencies and mouseover. Low mana alone cannot enable it. Holy Dungeon
and Holy Raid never schedule Lesser Heal.

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Mouseover healing | Off | Allow direct heals, including Penance, on a living friendly unit frame within 40 yards. Emergency healing runs first. Mouseover uses the routine per-spell thresholds. |
| Routine party Renew | Off | Enable general stationary party Renew and later moving top-ups. Does not disable tank Renew or the earlier moving rescue Renew. |
| Holy Binding talented | On | Turn off if you lack the talent. When you and another member both need routine Flash Heal, prefer the ally. At the emergency Flash threshold, prefer an ally only if their effective health percentage is at or below yours. Desperate Prayer and your emergency Shield still come first. |
| Emergency support health percent | 35% (10–60%) | Shadowform cancellation checks current health within 40 yards. The low-mana Holy Nova count uses effective health. |
| Emergency Flash Heal interrupts Heal | On | Allow emergency Flash Heal to interrupt Heal. Channel protection and other interruption rules remain unchanged. |
| Desperate Prayer health percent | 35% (0–100%) | Your health threshold for self-rescue with Desperate Prayer. |
| Emergency Power Word Shield health percent | 35% (0–100%) | Rescue shield threshold, respecting existing shields and Weakened Soul. |
| Emergency Flash Heal health percent | 35% (0–100%) | High-priority Flash Heal threshold. |
| Emergency Heal health percent | 35% (0–100%) | High-priority Heal threshold. |
| Tank Divine Grace health percent | 35% (0–50%) | Rescue a detected tank within 40 yards when effective health is below this setting and current health is below 50%. With no eligible tank, healing continues to the next action. |
| Emergency Penance health percent | 35% (0–100%) | High-priority stationary Penance threshold. |
| Penance health percent | 75% (0–100%) | Routine stationary Penance threshold, also used for mouseover. |
| Flash Heal health percent | 45% (20–90%) | Routine stationary Flash Heal threshold, including mouseover, at any mana level that can pay for the cast. |
| Greater Heal health percent | 65% (0–100%) | Routine stationary Greater Heal threshold, also used for mouseover. |
| Heal health percent | 70% (40–95%) | Routine stationary Heal threshold, also used for mouseover. |
| Renew health percent | 90% (50–100%) | Missing Renew threshold for tank upkeep and optional party Renew. Below the mana floor, tank upkeep also requires effective health below the moving rescue Renew setting. |
| Tank shield health percent | 90% (50–100%) | Shield the tank in combat below this raw health when Shield and Weakened Soul are absent. Below the mana floor, upkeep also requires movement and effective health below the moving rescue Renew setting. Emergency Shield has its own rule. |
| Non-tank shield health percent | 80% (0–100%) | Shield an injured DPS or healer, including yourself, in combat when current and effective health are both below this setting and mana meets the conservation floor. An existing Shield or Weakened Soul from any priest blocks the cast. Set to 0 for emergency-only shielding on non-tanks. |
| Prayer of Healing health percent | 70% (40–95%) | While stationary, check yourself first as the centre when enough members within 40 yards are below this effective health. Use available healing Inner Focus in combat or pay for Prayer when affordable. |
| Holy Nova injured-member health percent | 70% (0–100%) | With Automatic Holy Nova on, count injured members within 10 yards in combat. Below the mana floor, the required count must also be below the emergency support threshold. While moving, eligible Nova precedes rescue Renew. |
| Moving rescue Renew health percent | 70% (0–100%) | Apply missing rescue Renew while moving below this effective health. Also limits low-mana tank Renew and moving tank Shield. |
| Group heal injured members | 3 (2–5) | Required injured-member count for both Prayer of Healing and automatic Holy Nova. |

Discipline healing thresholds use **below**. Setting a threshold to zero
disables that trigger. Other rules can still use the same spell.
Emergency and routine settings are separate because emergency actions run earlier
and may interrupt casts. The current channel guard delays automatic rescue during
Penance.

When Prayer of Healing is due, Discipline tries Penance first on a patient
below both the Flash and Penance thresholds. A channel in progress takes
precedence over the spell queue. Discipline defers Fade and totem
shots during a critical injury even with automatic dispels disabled.
Discipline also defers Inner Fire while any member within 40 yards is below
the emergency threshold after incoming healing, even between pulls.
Routine Renew uses the same thresholds while moving and stationary. Moving
rescue Renew remains independent of optional party upkeep and the mana floor.

Discipline checks routine Shield after group heals and before routine Penance,
then Flash Heal, Greater Heal, tank Renew and Heal.
While moving, Discipline checks eligible Nova before routine Shield and rescue Renew.

Automatic Holy Nova in Solo Levelling, Levelling Dungeon and Discipline Dungeon Heal requires AoE to be on.
It skips if any detected enemy within 10 yards is idle. When enemies are nearby,
recognized crowd control on visible enemy nameplates also blocks Nova. Nameplate
checks can see farther than Nova's radius.

**Discipline mana, damage, buffs and utility**

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Conserve below mana percent | 30% (0–50%) | Limits Nova and tank upkeep to the cases described above. Defers optional party Renew and moving top-ups. In combat, also defers Inner Fire and Fear Ward. Direct heals, Prayer of Healing and moving rescue Renew stay eligible. |
| Mana-spending damage | Off | Allow Death, Pain and Smite when group health and mana permit. |
| Shadow Word Pain minimum target life (seconds) | 9 (0–30) | Skip optional Pain below this estimate. Set to 0 to use the existing health and mana rules alone. |
| Shadow Word: Death enemy health limit (HP) | 300 HP (0–5000) | With mana-spending damage enabled, try Death before Pain and Smite when the selected enemy is in combat and at or below this remaining HP. Requires your current health above 50%. Enter 0 to disable Death. |
| DPS minimum group health percent | 90% (0–100%) | You and living members within 40 yards must meet this threshold on current HP for Death, Pain, Smite, an enemy purge or an in-combat Fear Ward. Hostile actions skip recognized crowd control. An active wand attack continues under the client's usual rules. |
| DPS minimum mana percent | 60% (50–100%) | Mana to keep after Death, Pain, Smite or an enemy Dispel Magic. Wand filler has no mana requirement. |
| Allow wand fallback | On | Shoot after all eligible spells, even with mana-spending damage off. |
| Prefer wand filler | Off | Skip Smite and allow wand filler even with fallback off. |
| Automatic healing Inner Focus | On | In combat, prepare Inner Focus immediately before a qualifying Prayer of Healing or Greater Heal. Turning it off leaves both heals available at their normal mana cost. |
| Automatic Fade when holding threat | On | Allow Fade in combat when target threat is at least 3 or maximum nameplate threat is at least 2. |
| Maintain party buffs | On | Buff nearby allies with Fortitude, Divine Spirit and enabled Shadow Protection while out of combat. Use group Prayers when they save mana. Turn off for self-buffing only. |
| Maintain tank Fear Ward | Off | Apply a missing Ward to a detected tank within 30 yards before pulls. During combat, refresh it when group health and mana meet the configured thresholds. |
| Automatic dispels | On | Cleanse listed friendly debuffs and allow eligible enemy magic purges. All three dungeon profiles check urgent dispels before routine healing when pressure allows, including while moving. See [dispel priorities](reference/priest-dispels.md). |
| Purge enemy magic | On | With Automatic dispels on, remove a purgeable magic buff from your selected enemy within 30 yards when it is already fighting. Uses the group-health and post-cast mana floors even with paid damage off. Bind Dispel Magic for the hostile current target as well as for friendly members. |
| Maintain Shadow Protection | Off | Enable missing Shadow Protection on yourself and, when party buffs are enabled, other members. |
| Automatic Holy Nova | On | Use learned Nova for stacked injuries when AoE is on and the enemy safety checks above pass. |

#### First dungeon checks

Use ordinary pulls to check the following with your actual saved settings. In
**Debug > Auto-Snapshot**, enter the relevant heal's spell name, one spell at a
time, to capture suggested-spell snapshots without editing the rotation. Note the
recipient, health before/after healing and mana expenditure. A snapshot records a
suggestion, not proof that the cast completed; a pause without a suggestion also
needs a separate observation of the active cast/channel and injured member.

1. **Stationary tank healing:** observe Penance on and off cooldown, the direct
   heal selected, overhealing and when tank Shield becomes eligible. Check that
   Flash Heal is used for urgency rather than small, stable injuries.
2. **Movement:** in Discipline, check Holy Nova when enough injured members are within 10 yards.
   Check Shield or Renew for a single injury, then stop and verify direct healing resumes.
3. **A second member becomes critical:** compare this during Heal and during
   Penance. Record whether a rescue is suggested, its recipient and whether the
   original cast/channel stops. Penance is currently protected by the early guard.
4. **Incoming healing:** compare enough incoming healing to cover an injury with
   insufficient incoming healing. Watch for an unnecessary second cast or queued
   heal; effective-health checks do not themselves cancel either.
5. **Low mana and unavailable spells:** below the conservation floor, confirm
   appropriate emergency/direct-heal fallbacks. With Penance unavailable, check
   the remaining heals. In Holy, check tank recognition, Mending timing and mana.
   With no eligible tank, check the non-tank fallback below 80%.
   In Holy, check Prayer of Healing with three injured players including yourself,
   then check stationary Renew between pulls with a small deficit.

### Priest - Raid - Holy Heal

The [raid tankbuster audit](reference/priest-tankbusters-2026-12-20.md)
lists potential pre-shields. Boss casts do not currently trigger Shield.

Select **Priest - Raid - Holy Heal** for level 60 raids of 10 or
20 players. The v5.3 reference build is **17 Discipline / 34 Holy / 0 Shadow**.
The earlier **16/35/0** progression build below is an alternative. Learning
Holy Nova does not enable automatic Nova in this profile.

| Discipline (16) | Points | Holy (35) | Points |
| --- | --- | --- | --- |
| Twin Disciplines | 5/5 | Improved Renew | 3/3 |
| Silent Resolve | 3/3 | Holy Specialization | 5/5 |
| Mental Strength | 4/5 | Divine Fury | 5/5 |
| Inner Focus | 1/1 | Holy Nova | 1/1 |
| Meditation | 3/3 | Inspiration | 3/3 |
| | | Holy Reach | 2/2 |
| | | Improved Healing | 3/3 |
| | | Holy Binding | 1/1 |
| | | Litany of Light | 2/2 |
| | | Spirit of Redemption | 1/1 |
| | | Spiritual Guidance | 5/5 |
| | | Spiritual Healing | 3/3 |
| | | Prayer of Mending | 1/1 |

In the raid talent group, select **Priest - Raid - Holy Heal**, set **Keybinds >
AutoBind > Focus binds** to **Raid**, and run **AutoBind**. Verify the raid
focus assignment keys, the learned heals' `@focus` keys and the self-heals'
`@player` keys. You can keep the boss selected.

On Bandalar, the profile can shield a member
marked for Heaven's Wrath before impact. On Anara, after Mending and group
healing, it can shield a Lunar or Umbral Mark carrier during the run out.
Every Shield checks for any Priest's Shield and Weakened Soul.

**Prayer of Mending** prefers the assigned tank within 40 yards on the
opener and during low pressure, even with Fear Ward off. It falls back to
another tank, then an injured member below 75%. On later casts, an injured
member takes priority if at least three members within 40 yards and at least
half the living group are below 75% effective HP.

**Prayer of Healing** uses a separate count. At the defaults, at least three
players within 40 yards and half the living raid must be below 80% effective
HP. In a 20-player raid with everyone alive, that means ten injured players.
The priest must be stationary with nobody critical. The spell prefers a
qualifying recipient below 60%, then any qualifier. It heals the recipient's
party. The profile cannot tell how many injured players share that party.

**Rescues** precede Mending and group healing. Below 35% effective HP, the
profile checks Desperate Prayer for yourself, Divine Grace for another player
in the tank role and emergency Shield. Stationary Flash Heal follows. If
Flash is unavailable, Greater Heal can rescue any member below both the
Flash cutoff and 65%. Routine Greater Heal is tank-only. An emergency
instant may interrupt Greater Heal or Prayer of Healing in combat with more
than 0.3 seconds left. Channels are protected. Recovery of your focus does
not cancel a heal.

**Ala'ro on Elder Minderel** is the only supported friendly NPC. Target the
bear in combat within 40 yards and verify normal target bindings for Renew
and Greater Heal. Player rescues take priority. The profile checks Renew
while moving or with at least 6,000 net missing HP, and stationary Greater
Heal at the configured minimum. It skips Flash Heal on the bear. Change
targets at the phase transition. An ongoing cast can still finish.

| Holy Raid setting | Default (range) | What it controls |
| --- | --- | --- |
| Allow wand fallback | On | Shoot after the last tank follow-up. Critical injuries and friendly targets block new shots. |
| Ala'ro mana floor | 25% (0–100%) | Below the floor, pause paid Greater Heal on the bear until 90% actual HP. Renew and Greater Heal with active Inner Focus remain eligible. |
| Minimum missing HP for a large heal | 2,200 HP (500–5,000) | Net deficit for Ala'ro and routine tank Greater Heal. The tank must be at or above the Flash threshold and below 65%. |
| Automatic PoH injured share | 50% (30–100%) | Share of all living players required. Only qualifying players within 40 yards count toward it. |
| Widespread raid damage | 80% (0–100%) | Normal Prayer of Healing cutoff. Mending keeps its separate 75% check. |
| Power Overwhelming | 90% (0–100%) | Widens Prayer of Healing eligibility while you have the buff. Match the normal cutoff to disable widening. |
| Flash Heal | 50% (0–75%) | Stationary rescue before Mending and Prayer of Healing. |
| Stationary follow-up Flash Heal | 60% (0–75%) | At or above the rescue cutoff, require 1,000 net missing HP. Zero disables this follow-up. |
| Tank Flash Heal | 70% (0–75%) | Last stationary follow-up with your Renew and 1,000 net missing HP. Starts at the highest of 60% and the two Flash thresholds. |
| Holy Binding ally Flash Heal | 65% (0–90%) | Flash an ally when both of you are below the cutoff. Set to zero without the talent. |
| Tank / non-tank Renew | 90% / 85% (each 0–100%) | Apply your missing Renew. While moving, check patients below the Flash cutoff before Mending. |
| Maintain raid buffs / Shadow Protection | On / Off | Buff between pulls. Enable Shadow Protection separately. |
| Maintain tank Fear Ward | Off | Require a tank within 30 yards without any priest's Ward. In combat, also require at least 30% mana and 90% current HP on every living member within 40 yards. |
| Fear Ward and Mending tank | Automatic | If assigned, reserve Ward for this tank. Mending can fall back to another member. |
| Council - auto-dispel Lady Starsong Moonfire | Off | Off blocks all automatic Magic dispels on the carrier. Enable only when the tank expects prompt removal and can leave the pool. Check the saved value after importing. |
| Automatic dispels / Prioritize important dispels | On / On | Listed effects only, within 30 yards in combat. See [shared dispel rules](#shared-controls-and-bindings). |

Shared mana settings still apply in raid. Check tank recognition, personal
and raid healing bindings, and Prayer of Healing recipients before relying
on the profile.

### Priest Shadow DPS - Forever v7.5

Select **Priest Shadow DPS - Forever v7.5** for level 60 dungeons and 10- or
20-player raids. The filename is unchanged. Review the new settings after
switching profiles. There are no encounter-specific rules.

**Before the pull**, select the right enemy and time Mind Blast manually.
Automatic damage waits until both you and your selected enemy are in combat.
Leave Force Combat off for this protection. Once you are fighting, an enemy
engaged by another group can still qualify. Auto Combat does not control this profile.
Target changes, potions, Vampiric Embrace, Silence, dispels, racials
and group buffs other than optional Fear Ward are manual.

#### Level 60 reference build

[MythicSim Tier 1 Shadow](https://www.mythicsim.com/wow-forever/bis/shadow-priest)
uses **17 Discipline / 0 Holy / 34 Shadow**. Talent string
`00530500103--50042201241302251`. This is a reference build, not a talent check.

| Discipline (17) | Points | Shadow (34) | Points |
| --- | --- | --- | --- |
| Twin Disciplines | 5/5 | Shadow Focus | 5/5 |
| Silent Resolve | 3/3 | Improved Mind Blast | 4/5 |
| Mental Strength | 5/5 | Improved Shadow Word: Pain | 2/2 |
| Inner Focus | 1/1 | Shadow Reach | 2/2 |
| Meditation | 3/3 | Mind Flay | 1/1 |
| | | Improved Mind Flay | 2/2 |
| | | Dark Inspiration | 4/5 |
| | | Vampiric Embrace | 1/1 |
| | | Shadow Weaving | 3/3 |
| | | Devouring Contagion | 2/2 |
| | | Early Demise | 2/2 |
| | | Darkness | 5/5 |
| | | Shadowform | 1/1 |

#### Priority and controls

With a living, attackable enemy in combat selected, the default order is
**missing Pain → missing Plague → eligible mouseover Pain → Mind Blast →
Death → Focus when eligible → Mind Flay → Shoot**. Stand still for Blast, Flay and Shoot.
Plague always uses the selected target. It has no creature-type or remaining
lifetime check. Tab changes the target for the entire rotation.

Inner Fire and Shadowform are maintained in and out of combat. A channel
holds the profile's spell queue, utility and damage. An active Focus can put
a new Flay ahead of the queue, Shield and Fade. **Use a direct key for an
urgent rescue.** Pause the rotation to stay out of form for healing.

**CDs on** allows Inner Focus, its optional Analyzer macro and Eye of the Beast
on any engaged enemy. Keep **CDs off** on trash to save them for the next
boss. Switching CDs off after Focus still lets Mind Flay use the buff.
A target change can send that Flay to a different enemy.

| Setting | Default | Behaviour |
| --- | --- | --- |
| Inner Focus before Mind Flay | On | With CDs on and the priest in combat, wait for at least four of your Shadow Weaving stacks and a ready, in-range Flay at filler priority. Disable this setting for manual pairing. |
| Use Eye of the Beast after Inner Focus | On | Requires CDs on and a recorded Focus this fight, including a manual one. Disable separately for manual Eye use. |
| Minimum seconds after Inner Focus for Eye | 20 s (20–90) | Counts from the latest Focus cast even if Analyzer failed. Eye can fire late or miss the fight. |
| Use Shadow Word Death on cooldown | On | Selected enemy only. Disable before dangerous damage. |
| Minimum priest health percent for Death | 70% (50–100) | Current HP only. A nonlethal hit can cost 30% of maximum HP in backlash. |
| Mouseover Pain in AoE | On | Requires AoE, your combat flag, an eligible selected enemy and a hovered enemy fighting your group. Verify the mouseover binding or disable for Tab only. |
| Allow consecutive Pain casts | On | With AoE on, removes the two-second retry check for both bindings. Turn off if the same enemy gets duplicate casts. |
| Prioritise mouseover Pain before Blast and Death | On | Turn off to put both direct attacks ahead of mouseover Pain. |
| Minimum estimated add lifetime for mouseover Pain | 0 s (0–24) | Zero disables the check. A positive cutoff skips shorter positive estimates. Unknown estimates still pass. Never affects Tab targeting. |
| Allow wand fallback | On | Shoot only if no spell qualifies, including Mind Flay. |
| Fade at high threat | On | Checks selected-target threat level 2 or 3 while in combat. |
| Maintain tank Fear Ward | Off | Ward an unprotected tank within 30 yards between casts and channels. Check group bindings. |
| Fear Ward tank | Automatic | Choose a tank to reserve Ward for them even when they are already warded or out of range. |
| Shield yourself below 35% health | Off | Requires combat, a self binding, both current and effective HP below 35%, no Shield and no Weakened Soul. |

#### Optional Weakness Analyzer macro

Use a plain **Inner Focus** binding to keep Analyzer manual.
To try both together, equip [Weakness Analyzer](https://db.icy-veins.com/wow-forever/items/272438)
and put this macro on the **Inner Focus** binding for endgame Shadow.
Keep Mind Flay on a separate key. This macro does not target `@focus`.

```text
#showtooltip Inner Focus
/cast [combat,nochanneling] Inner Focus
/use [combat,nochanneling] Weakness Analyzer
```

The two lines act independently. Pressing the macro yourself can spend
Analyzer even if Focus fails or the rotation's CDs toggle is off. Keep the
plain key for Solo and other profiles that need independent Focus timing.
Verify that Simia still activates Focus and check Analyzer's own cooldown.

For [Eye of the Beast](https://db.icy-veins.com/wow-forever/items/13968),
check the slot binding in either trinket slot. Watch for the split icon during
a global cooldown after an instant while stationary, in line of sight and in
Blast range. Verify the item actually goes on cooldown. Eye checks its own
readiness and Focus timing. It never checks whether Analyzer fired.

To pair Focus with Blast manually, turn off **Inner Focus before Mind Flay**
and press Focus immediately before Blast. The
[Shadow audit](reference/shadow-audit-2026-12-30.md) explains the crit
interaction and lists in-game checks for both profiles.

### Shared controls and bindings

**Use time-to-die estimates** defaults on in Solo Levelling, Levelling Dungeon
and Discipline Dungeon Heal. Neither Holy healer uses these damage settings.

All four healers default **Automatic dispels** and **Prioritize important
dispels** to On. Only listed effects trigger a cleanse within 30 yards.
Raid cleansing requires combat. Levelling Dungeon and both Holy profiles wait for casts and channels.
Only Discipline offers **Interrupt heals for important dispels**, off by default.

- Urgent cleanses go first unless one member is below 35% effective HP or
  three are below 50% within 40 yards. Only Discipline can adjust those
  thresholds. Under pressure, healing goes first and routine cleanses wait.
- In raid, Bandalar's Roots plus Heaven's Wrath takes first dispel priority.
  Other urgent Magic effects favor tanks. Mistrot, Dreadful Screech, Lucent
  Beam and Fel Kindling are urgent. Wither uses Cure Disease. All four
  healers treat Lunar Cascade as routine.
- Coordinate Mark of Chaos, Arcane Bloom and Anara's Marks and Fires.
  These and Primal Attraction block all automatic Magic removal on the
  affected player. Raid also protects Soul Rip and, by default, Council
  Moonfire. Mycosis blocks Disease removal. Raid uses Cure Disease.
  Dungeons try Abolish Disease first, then Cure if unavailable.

See the [dispel notes](reference/priest-dispels.md) and [ID audit](reference/priest-dispel-ids.csv).
After editing the [shared lists](tools/priest_dispels.yaml), run
`python tools/sync_priest_dispels.py` from the repository root. Verify with
`python tools/sync_priest_dispels.py --check` and `python tools/test_priest_dispels.py`.
These maintenance commands require Python 3 and PyYAML. Players only need
the selected profile and their usual shared rotation data.

Solo Levelling keeps **Utility > Automatic dispels** on by default with its own
limited Magic and Disease list. It does not use the healer priority controls.

These tables cover the profiles' own settings. Additional shared settings cover
targeting, combat, consumables and resurrection. In the levelling profile,
**Auto Target (Ranged)** enables replacement targeting for the selected situations
(no target, dead target or distant target); clear those choices if you want manual
enemy targeting. **Mouseover Pain only runs while you are in combat** and skips
recognized crowd control from any caster. Selected-target Pain can still tag on
the pull. Auto Combat continues to control other engagement rules;
it is not a master switch for every buff or healing action.

Spells need working bindings for the intended recipient. The healer uses general
member cycling, while levelling party assistance uses party cycling; neither
profile creates missing bindings. Mouseover healing/resurrection needs the
matching mouseover bindings.

**Idle wand shots** default on in all six profiles. Equip a wand and bind
**Shoot**. Both you and your selected enemy must be in combat, within 30 yards
of each other. New shots wait until you are stationary, between casts and
channels, with the wand idle. Recognized crowd control blocks a new shot.
Healers also check for critical patients within 40 yards. The damage health
and mana floors do not apply to Shoot. These checks do not stop an active wand.

To disable idle shots, set Solo's **Wand use** to **Off** or uncheck
**Allow wand fallback** in the other profiles. In Levelling Dungeon and
Discipline, also leave **Prefer wand filler** off.

**Wand mouseover totems** is separate and defaults on in Discipline only.
Bind **Shoot @mouseover** or disable this option. A hostile totem within
30 yards takes priority over routine healing and damage. Outside combat,
the shot can start a pull if Auto Combat is enabled.

The wand test showed one mouseover shot and repeated selected-target shots.
You can restore the original One Button Assist and Mind Vision bindings.

A missing-keybind message is a setup issue to investigate,
not something a higher health threshold fixes.

## Release status

Current release **1.2.0** was finalized on 21 November 2026. See `CHANGELOG.md` for changes by profile.

Static validation does not certify in-game behaviour. Verify self/member healing
bindings, emergency response during channels and Prayer of Healing recipient
coverage before relying on these profiles in difficult content.

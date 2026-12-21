# Forever Priest rotations

Custom Priest rotations for **WoW Forever, levels 1–60**.

| Rotation | Purpose |
| --- | --- |
| Priest Levelling (`priest-levelling.yaml`) | Solo levelling with conditional Shadowform damage and healing support. |
| Priest Discipline Dungeon Heal (`priest-dungeon-heal.yaml`) | Levels 1-60, traditional shields and Penance. |
| Priest Holy Dungeon Heal (`priest-holy-dungeon-heal.yaml`) | Level 60 Holy with Prayer of Mending and party Renew. |
| Priest Holy Raid Heal (`priest-holy-raid-heal.yaml`) | Level 60 deep Holy raid healing with Prayer of Mending and emergency shields. |
| Priest Shadow DPS (`priest-shadow-endgame-dps.yaml`) | Level 60 raid and dungeon damage with rotational Death, optional Inner Focus and mouseover Pain. |

## Setup

1. Use an existing Forever setup with its shared rotation data.
2. Copy the desired YAML files into `<application folder>/forever/custom/` or `<application folder>/forever/`.
3. Select the profile in the rotation selector and review its settings and bindings before combat.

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
Shield still checks current health, and the raid profile also requires low
effective health. Fear, form/support triggers, damage gates and Death's
survival checks still use current health.

The levelling and healing profiles compare mana costs before buffing the group between pulls.
For each buff, they count living members within 30 yards, including you, who
lack both the single buff and its Prayer from any priest. Camp Benefits counts
as Fortitude coverage. With **Maintain party buffs** on, the priest casts the
Prayer on themselves if it is ready, at least two people need it, and it costs
less mana than the single casts combined. A tie favors singles. Bind each
learned Prayer for self-casting and carry its reagent if your build requires one.

### Priest Levelling

Leave Shadowform manually to heal. Once learned, Mind Flay can fill before
Shadowform. Without it, offensive Penance and Smite remain available outside
form. A stationary pull tries Mind Blast first, with Inner Focus when available
and CDs enabled. Moving or choosing instant tagging puts Pain first.
Both damage profiles wait for DoTs to expire and skip recognized crowd control.
AoE enables mouseover Pain and levelling Death only against enemies in combat
with a group threat or targeting signal. Bind those mouseover variants.
Levelling and Shadow DPS wait two seconds after a successful Pain cast before suggesting
Pain again through either binding. This can delay a second target or a retry
after a resist. Other spells stay available during this window.

| Setting | Default | Behaviour |
| --- | --- | --- |
| Wand use | Off | Equip a wand and bind Shoot first. Fallback only shoots when no spell qualifies. Conserve mana also shoots below 35% mana or with at most three seconds left on a non-boss. Without a positive estimate it uses 15% enemy HP for finishing. |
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
| Emergency Psychic Scream | Off | Requires emergency health and two engaged enemies within eight yards. |
| Automatic Holy Nova | Off | Moving outside form with AoE enabled, two nearby engaged enemies and no detected nearby idle enemies or visible listed control effects. |
| Maintain party buffs | On | Fortitude and Divine Spirit between pulls. |
| Maintain Shadow Protection | Off | Include Shadow Protection between pulls. |
| Automatic dispels | On | See the shared dispel list below. |

The old wand switches no longer control this profile. Choose a wand mode after
checking your binding. Totem shots are manual. The separate below-20% Death
override and independent party and out-of-combat healing sliders have been retired.
See [Icy Veins' levelling rotation](https://www.icy-veins.com/wow-forever/shadow-priest-leveling)
for the reasoning behind finishing with a wand.

### Priest dungeon healing

Select **Priest Discipline Dungeon Heal** for the original dungeon profile or
**Priest Holy Dungeon Heal** for level 60 Holy with Prayer of Mending.
The selector replaces the Healing Build dropdown. Forever saves your selection
per talent group. Check the profile when changing talents within a group.
Discipline retains the original filename and healing keys. Check saved values
after the display name change. Holy has separate healing settings, including
Healthstone and potion sliders under **Holy Healing**. The shared Defensives
sliders still apply to Discipline.

Keep the boss targeted. Automatic healing includes you and uses reported tank
roles. Verify self and member bindings. Optional stationary mouseover follows
emergencies in both profiles and urgent Flash Heal in Holy.

#### Holy dungeon defaults

The [six Stratholme runs](reference/holy-stratholme-2026-12-13/README.md)
inform these starting values. [Method's dungeon guidance](https://www.method.gg/wow-forever/class-guides/holy-priest/rotation-and-playstyle)
also favors Mending on tank contact.

| Setting | Holy | Discipline |
| --- | --- | --- |
| Flash Heal | Below 50%, before routine dispels and Mending | Below 45%, after routine Penance |
| Routine Shield, tank / other | 50% / 40%, both current and effective HP | 90% / 80%, current HP for tanks |
| Routine Renew, tank / other | 90% / 85%, party enabled | 90% for both, party disabled |
| Prayer of Mending | Tank at or below 100%, then non-tank below 80% if no eligible tank | Omitted |
| Penance | Omitted | Emergency 35%, routine 75% |

Holy keeps Mending available below the 30% mana floor while in combat.
It waits while a member within 40 yards is below the emergency support
threshold. Set the non-tank Mending slider to zero for tank-only use.
Holy tries group healing after Mending, then Greater Heal, routine Shield,
tank Renew, Heal and optional party Renew. While moving, Holy
tries routine Shield and rescue Renew before Mending and eligible Nova.
Routine dispels follow the healing pass. Both profiles protect active channels.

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
**Priest Holy Dungeon Heal**. Soul Warding still
respects the target's Weakened Soul lockout. Let useful Penance ticks finish, reserve Flash
Heal for speed, and alternate useful heals for Litany rather than adding casts
just for its refund. With Holy Binding, Flash Heal on another member also heals
you for 50% of the healing done.

**Discipline healing controls**

Holy has independent settings with the same starting values except as listed above.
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
precedence over the spell queue. Both dungeon profiles defer Fade and totem
shots during a critical injury even with automatic dispels disabled.
Discipline also defers Inner Fire while any member within 40 yards is below
the emergency threshold after incoming healing, even between pulls.
Routine Renew uses the same thresholds while moving and stationary. Moving
rescue Renew remains independent of optional party upkeep and the mana floor.

Discipline checks routine Shield after group heals and before routine Penance,
then Flash Heal, Greater Heal, tank Renew and Heal.
While moving, Discipline checks eligible Nova before routine Shield and rescue Renew.

Automatic Holy Nova in Solo Levelling and Dungeon Heal requires AoE to be on.
It skips if any detected enemy within 10 yards is idle. When enemies are nearby,
recognized crowd control on visible enemy nameplates also blocks Nova. Nameplate
checks can see farther than Nova's radius.

**Mana, damage, buffs and utility:**

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Conserve below mana percent | 30% (0–50%) | Limits Nova and tank upkeep to the cases described above. Defers optional party Renew and moving top-ups. In combat, also defers Inner Fire and Fear Ward. Holy Mending, direct heals, Prayer of Healing and moving rescue Renew stay eligible. |
| Mana-spending damage | Off | Allow Death, Pain and Smite when group health and mana permit. |
| Shadow Word Pain minimum target life (seconds) | 9 (0–30) | Skip optional Pain below this estimate. Set to 0 to use the existing health and mana rules alone. |
| Shadow Word: Death enemy health limit (HP) | 300 HP (0–5000) | With mana-spending damage enabled, try Death before Pain and Smite when the selected enemy is in combat and at or below this remaining HP. Requires your current health above 50%. Enter 0 to disable Death. |
| DPS minimum group health percent | 90% (0–100%) | You and living members within 40 yards must meet this threshold on current HP for Death, Pain, Smite, an enemy purge or an in-combat Fear Ward. Hostile actions skip recognized crowd control. An active wand attack continues under the client's usual rules. |
| DPS minimum mana percent | 60% (50–100%) | Mana to keep after Death, Pain, Smite or an enemy Dispel Magic. Wand filler has no mana requirement. |
| Prefer wand filler | Off | Skip Smite and allow wand filler even with mana-spending damage off. |
| Automatic healing Inner Focus | On | In combat, prepare Inner Focus immediately before a qualifying Prayer of Healing or Greater Heal. Turning it off leaves both heals available at their normal mana cost. |
| Automatic Fade when holding threat | On | Allow Fade in combat when target threat is at least 3 or maximum nameplate threat is at least 2. |
| Maintain party buffs | On | Buff nearby allies with Fortitude, Divine Spirit and enabled Shadow Protection while out of combat. Use group Prayers when they save mana. Turn off for self-buffing only. |
| Maintain tank Fear Ward | Off | Apply a missing Ward to a detected tank within 30 yards before pulls. During combat, refresh it when group health and mana meet the configured thresholds. |
| Automatic dispels | On | Cleanse listed friendly debuffs and allow eligible enemy magic purges. Both dungeon profiles check urgent dispels before routine healing, including while moving. See [dispel priorities](reference/priest-dispels.md). |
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
2. **Movement:** check Holy Nova when enough injured members are within 10 yards.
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
   When several members are injured, also verify Prayer of Healing's actual recipients.

### Priest Holy Raid Heal

The [raid tankbuster audit](reference/priest-tankbusters-2026-12-20.md)
lists potential pre-shields. Boss casts do not currently trigger Shield.

For a 20-player progression raid at level 60, start with **16 Discipline /
35 Holy / 0 Shadow**.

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

In the raid talent group, select **Priest Holy Raid Heal**, set **Keybinds >
AutoBind > Focus binds** to **Raid**, and run **AutoBind**. Verify the raid
focus assignment keys, the learned heals' `@focus` keys and the self-heals'
`@player` keys. You can keep the boss selected.

Emergency healing comes first. On Bandalar, the profile can shield a member
marked for Heaven's Wrath before impact. On Anara, after Mending and group
healing, it can shield a Lunar or Umbral Mark carrier during the run out.
Every Shield checks for any Priest's Shield and Weakened Soul.

Prayer of Mending prefers the assigned tank within 40 yards on every cast, even
with Fear Ward off. Without an eligible assignment, it opens on an in-range
tank when available. During widespread damage, later casts prefer an injured
member. Otherwise it tries an in-range tank, then a member below 75% effective HP.
Prayer of Healing uses the same injury count and targets an injured member's
party. Injuries spread across several parties can reduce its return. When the
raid meets that count and an ally falls below the Flash Heal threshold, the
stationary Priest tries Mending and Prayer of Healing before Flash Heal. An
in-range member below the emergency threshold keeps rescue heals first.
When exactly one member within 40 yards is below 75% effective HP or the
Greater Heal threshold, the stationary Priest first applies a missing Renew if
their role's Renew setting allows it. Emergency and Flash Heal thresholds take
precedence. An active Inner Focus is reserved for the direct heal on this path.
If the member is still below the Greater Heal threshold on the next decision, Greater Heal can start.
Inner Focus can prepare Prayer of Healing or Greater Heal, including the
spot rescue and selected NPC fallbacks. A higher priority action can still
consume the buff on the next evaluation.

During Greater Heal or Prayer of Healing with more than 0.3 seconds left,
an eligible emergency Desperate Prayer, Divine Grace or Shield can interrupt.
This uses group effective HP without assuming focus identifies the recipient.
It can also interrupt a heal on the same patient or an NPC. Channels are protected.
The experimental
Greater Heal cancellation assumes focus stays on the ally receiving the heal.
Turn it off for manual healing on a different recipient, including a friendly NPC.

**Heal selected friendly NPC** is off by default. Before enabling it, verify
that the ordinary bindings for Power Word: Shield, Flash Heal, Greater Heal
and Renew heal your selected friendly target. Keep the existing raid focus
and self bindings. In combat, select a healable friendly NPC within 40 yards.
No mouseover or focus assignment is needed. A positive NPC ID identifies a
candidate, including some pets or summons. It cannot establish that an encounter
allows healing. Deselect an ineligible target if casts fail.

An in-range critical raid member blocks new NPC heals. After raid spot rescues,
an urgent NPC can receive an emergency Shield, stationary Flash Heal or Greater
Heal, or Renew. Routine NPC healing follows raid healing. Renew uses the
same non-tank threshold at rest and in motion. The NPC does not count towards raid
damage or receive automatic dispels. While this option is on, focus-based
Greater Heal cancellation is suspended for all recipients, including after a
target switch. Finish or manually stop an ongoing cast before switching patients.

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Heal selected friendly NPC | Off | Use the selected friendly NPC as an additional in-combat patient. Suspends automatic Greater Heal cancellation. |
| Emergency instants below health | 35% (0–50%) | Desperate Prayer on yourself, Divine Grace on an eligible ally and emergency Power Word: Shield. Shield requires both current and effective health below this threshold, with neither an existing Shield nor Weakened Soul. |
| Divine Grace — Tanks Only | On | Reserve Divine Grace for tanks. Turn off to try another ally if no tank qualifies. The recipient must be someone other than you, within 40 yards, below 50% actual HP and below the emergency effective HP threshold. |
| Flash Heal below effective health | 50% (0–75%) | Stationary spot heal. During widespread injury with nobody critical, try Mending and Prayer of Healing first. If those are unavailable, resume spot healing. |
| Holy Binding ally Flash Heal | 65% (0–90%) | Flash Heal an injured ally when both of you are below this value. Set to zero if you lack Holy Binding. |
| Widespread raid damage | 75% (0–100%) | At least three members within 40 yards and at least half the living raid must be below this effective HP. Enables stationary Prayer of Healing and raid targeting for subsequent Mending casts. Set to zero to disable this rule. |
| Greater Heal below effective health | 50% (0–95%) | At the defaults, Flash Heal takes priority whenever both can cast. Raise Greater Heal above the Flash Heal threshold to allow routine stationary casts in the gap. |
| Cancel Greater Heal on recovery (experimental) | On | In combat, stop Greater Heal when your living friendly focus and you are both at 95% actual HP or higher and neither has a healing absorb. The first 0.3 seconds give focus time to update, and the final 0.3 seconds are reserved for the cast to land. Requiring your own recovery protects self-heals when focus still points at a previous ally. Incoming heals alone cannot trigger this check. |
| Tank Renew below effective health | 90% (0–100%) | Apply your missing Renew to an injured tank in combat. |
| Non-tank Renew below effective health | 85% (0–100%) | Apply your own missing Renew to an injured non-tank, including while moving. While moving, check patients below the Flash threshold before Mending, subject to their role limit. Renew can precede a routine direct heal for one isolated injury. Another Priest's Renew can tick alongside yours. |
| Maintain raid buffs | On | Maintain Fortitude and Divine Spirit between pulls. Use raid Prayers when they save mana. Inner Fire also refreshes between pulls. |
| Maintain Shadow Protection | Off | Maintain Shadow Protection between pulls. With raid buffs on, also buff nearby members and use Prayer of Shadow Protection when it saves mana. |
| Maintain tank Fear Ward | Off | Ward a tank within 30 yards only when that tank has no Fear Ward from any Priest. In combat, requires at least 30% mana and at least 90% current HP on every living member within 40 yards. |
| Fear Ward and Mending tank | Automatic | Prayer of Mending tries the selected tank first and falls back if unavailable. Fear Ward is reserved for that tank while assigned and skips them if already warded or beyond 30 yards. |
| Allow wand fallback | On | Equip a wand and bind Shoot. After all healing and utility, start wanding a selected enemy in combat within 30 yards while stationary. The profile skips recognized crowd control and an already-active wand. A critical injury alone does not block the final fallback if all heals fail. |
| Automatic dispels | On | Cleanse within 30 yards. When the injury overrides are clear, free a rooted Heaven's Wrath carrier first on Bandalar. Tanks have priority for other urgent Magic. |
| Only dispel listed effects | On | Turn off to also cleanse unlisted Magic and Disease. In either mode, coordinate Mark of Chaos manually. Dispel Arcane Bloom and Anara's Marks and Fires after the carrier moves clear. Manually cure Mycosis once the carrier reaches the agreed spot. |

### Priest Shadow DPS

Use the same profile for level 60 raids and dungeons. It replaces Shadow
Dungeon DPS. Select **Priest Shadow DPS** after upgrading. Dungeon utility
such as automatic dispels, group buffing, mouseover Death and wanding is
manual here. Check saved Vampiric Embrace settings when switching to raid DPS.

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

The profile maintains Inner Fire and Shadowform even in combat. Routine damage,
buffs, Fade and Shield wait for Mind Flay to finish. The manual spell queue and
optional Silence take priority over that check. **Enable the rotation only when ready to attack.**
It can pull an idle selected enemy or break crowd control, even with Auto Combat
off. Pause it if you want to stay out of Shadowform to heal.

Mind Blast is the first damage spell, followed by missing Pain, Plague,
Death, optional mouseover Pain, optional Vampiric Embrace and Mind Flay.
Both Pain bindings share a two-second retry window across all enemies. During
that window other spells stay eligible, even if the aura still reads missing.
Mind Blast and Mind Flay require standing still. Simia handles range, cooldowns
and usability. Mind Blast can open before combat, still works without Shadowform
and ignores estimates of enemy lifetime. An active Inner Focus moves Mind Blast
ahead of Fade and routine buffs when the pairing option is enabled. Emergency
Shield retains priority. A target swap, movement or unavailable Blast can still
let another spell use Focus.
Bind Fear Ward for friendly group members if you enable tank upkeep. Other
group buffs, dispels, consumables, racials, wanding and target changes remain manual.

| Setting | Default | Behaviour |
| --- | --- | --- |
| Use Shadow Word Death on cooldown | On | Uses Death on the selected enemy throughout the fight. Disable before dangerous incoming damage. |
| Minimum priest health percent for Death | 70% | Checks current HP only. Backlash and a boss hit can still kill you. |
| Inner Focus for Mind Blast | On | With CDs enabled, prepare while stationary, outside a cast, with five of your Shadow Weaving stacks and a ready, in-range Blast. Normal damage continues without the talent. |
| Check disease eligibility for Plague | On | Skip elemental and mechanical units for selected and mouseover Plague. Disable for exceptions. This only bypasses the creature-type filter. |
| Maintain Vampiric Embrace | Off | Enable for group healing on your selected enemy. |
| Fade at high threat | On | React to threat level 2 or 3. Disable for manual threat control. |
| Maintain tank Fear Ward | Off | Cast when ready on a tank within 30 yards who lacks Fear Ward from any Priest. Works in and out of combat, including while moving. Waits for casts and channels. |
| Fear Ward tank | Automatic | Leave empty for any eligible tank. Selecting one reserves the ward for them even when they are out of range or already protected. |
| Interrupt with Silence | Off | Requires learned Silence. Can interrupt your own Mind Flay. |
| Shield yourself below 35% health | Off | Requires current and effective HP below 35%, and a self binding. Waits for casts and channels. |
| Mouseover Plague in AoE | Off | Enable only with Devouring Contagion and a verified mouseover Plague binding. Hover a dying engaged enemy with under twelve seconds left, or under 20% HP if the estimate is nonpositive. This spends the primary Plague cooldown. |
| Mouseover Pain in AoE | On | Enable AoE and hover an engaged enemy. Bind mouseover Pain or disable this option. Death stays on your selected target. |

Check a boss pull for full Mind Flay channels and Inner Focus consumption by
Mind Blast. On trash, try moving with a second enemy hovered, then switch AoE
off. Confirm Pain stays on your selected target alone after existing DoTs expire.
This differs from the [MythicSim Shadow preset](https://api.mythicsim.com/api/forever/rotations?spec=Shadow%20Priest)
when both Mind Blast and DoTs are due. Mind Blast takes priority here, and
only optional mouseover Plague uses an enemy lifetime estimate. See the
[timing comparison](reference/shadow-priority-2026-12-14.md) for the trade-off.

### Shared controls and bindings

**Use time-to-die estimates** defaults on in Levelling and Dungeon
Heal. Turn it off to bypass lifetime checks. Dungeon Heal retains its own Pain
refresh window and lifetime slider.

All three healers have their own **Dispels** section. Automatic dispels and
**Prioritize important dispels** default on. The friendly range is 30 yards.
The raid profile cleanses in combat only.

- Urgent effects go first unless one member is below 35% effective HP or
  three members are below 50% within 40 yards. Each threshold is adjustable.
  Under pressure, urgent dispels wait until after healing and routine dispels pause.
- **Interrupt heals for important dispels** defaults off. Enabling it allows
  urgent dispels to break selected direct heals and Prayer of Healing outside
  those emergencies. Dispels always wait for channels.
- The [classification and maintenance notes](reference/priest-dispels.md)
  explain manual protections, ignored effects and the
  [shared ID lists](tools/priest_dispels.yaml). After changing the lists,
  run `python tools/sync_priest_dispels.py` to update the standalone profiles.

Levelling keeps **Utility > Automatic dispels** on by default with its own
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

| Wand setting | Default | Setup and behavior |
| --- | --- | --- |
| Allow wand fallback | On | Equip a wand and bind **Shoot**. This switch is for the healing profiles. Levelling has its own **Wand use** menu. Filler can start within 30 yards while you and the selected enemy are in combat. Both dungeon profiles skip new shots during a critical injury. Otherwise Shoot can fill idle time below the DPS health and mana floors, even with mana-spending damage off. |
| Wand mouseover totems | On | Dungeon healing profiles only. Requires a wand and a **Shoot @mouseover** binding. A living, attackable enemy totem within 30 yards takes priority over routine healing and damage. Priority cleansing and emergency protection take precedence. Outside combat, the shot can start a pull if Auto Combat is enabled. |

After updating Simia, check the **Shoot** binding and, for dungeon totems,
**Shoot @mouseover**. The profiles no longer use One Button Assist or Mind
Vision for wanding. You can restore those bindings to their original purpose.
If you lack a mouseover Shoot binding, turn off **Wand mouseover totems**.

Both actions wait until you are stationary, between casts and channels,
and the wand is idle. In the wand test, selected-target Shoot repeated and
mouseover Shoot fired once. The dungeon profiles use mouseover for totems
and selected-target Shoot for sustained wanding.

A missing-keybind message is a setup issue to investigate,
not something a higher health threshold fixes.

## Release status

Current release **1.2.0** was finalized on 21 November 2026. See `CHANGELOG.md` for changes by profile.

Static validation does not certify in-game behaviour. Verify self/member healing
bindings, emergency response during channels and Prayer of Healing recipient
coverage before relying on these profiles in difficult content.

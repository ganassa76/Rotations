# Forever Priest rotations

Custom Priest rotations for **WoW Forever, levels 1–60**.

| Rotation | Purpose |
| --- | --- |
| Priest Levelling (`priest-levelling.yaml`) | Solo levelling with conditional Shadowform damage and healing support. |
| Priest Dungeon Heal (`priest-dungeon-heal.yaml`) | Five-player dungeon healing, levels 1-60, including Penance and Prayer of Mending builds. |
| Priest Holy Raid Heal (`priest-holy-raid-heal.yaml`) | Level 60 deep Holy raid healing with Prayer of Mending and emergency shields. |
| Priest Shadow - Dungeon DPS (`priest-shadow-dungeon-dps.yaml`) | Level 60 five-player damage, with sustained boss damage, controlled multi-dotting and party mana support. |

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

The profiles compare mana costs before buffing the group between pulls.
For each buff, they count living members within 30 yards, including you, who
lack both the single buff and its Prayer from any priest. Camp Benefits counts
as Fortitude coverage. With **Maintain party buffs** on, the priest casts the
Prayer on themselves if it is ready, at least two people need it, and it costs
less mana than the single casts combined. A tie favors singles. Bind each
learned Prayer for self-casting and carry its reagent if your build requires one.

### Priest Levelling

Leave Shadowform manually when healing is needed. Devouring Plague and Mind Flay
require active Shadowform. Routine direct heals run before Renew and damage.
When grouped between pulls, the profile uses member bindings to apply learned
Fortitude and Divine Spirit to party members within 30 yards who lack them.
Fortitude skips anyone with Camp Benefits.

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Skip Mind Blast | Off | Skip automatic Mind Blast, including the opener, and its opener Inner Focus preparation. Does not affect other damage spells. |
| Shadow Word Pain minimum target life (seconds) | 9 (0–30) | Skip Pain applications and refreshes below this estimate. Selected-target pulls bypass the cutoff for tagging. Mouseover Pain uses the hovered enemy’s estimate. |
| Devouring Plague minimum target life (seconds) | 0 (0–30) | Raise to skip short-lived targets in Shadowform. At 0, dying enemies remain eligible for Plague. |
| Maintain party buffs | On | Buff nearby allies between pulls with Fortitude, Divine Spirit and enabled Shadow Protection. Turn off for self-buffing only. |
| Maintain Shadow Protection | Off | Maintain Shadow Protection between pulls on yourself and, with party buffs enabled, on allies. |
| Mind Blast minimum enemy health percent | 0% (0–100%) | Start Mind Blast only at or above this enemy health. For example, 30% permits it at 30–100% and skips it below 30%. Applies to the opener and later casts, plus opener Inner Focus preparation. 0 removes the HP limit; Skip Mind Blast overrides it. Does not cancel a cast already started. |
| Prefer wand filler | Off | Allow wand filler and skip Smite and offensive Penance. Mind Flay still precedes the wand in Shadowform. |
| Emergency health percent | 35% (10–50%) | Below this, prioritise available self/party rescue spells. Most damage requires your health at or above it; Death also has its own minimum. |
| Emergency Flash Heal interrupts slow heals | On | Let emergency self/party Flash Heal interrupt Heal or Lesser Heal when its emergency health condition passes. Off restores the previous protection for those casts; it does not disable emergency Flash Heal or change other interruption rules. |
| Direct heal health percent | 50% (20–80%) | In combat, try Heal, then Lesser Heal, then Flash Heal below this health. Also controls the moving self-shield threshold. |
| Party member heal health percent | 50% (20–80%) | In combat, try direct heals, then missing Renew, on other party members below this health. Emergency assistance uses the emergency threshold instead. |
| Renew health percent | 70% (30–90%) | Apply missing Renew to yourself below this health in combat, outside Shadowform. |
| Out-of-combat heal health percent | 70% (0–95%) | Below this, try stationary Heal/Lesser Heal outside combat and Shadowform. Also sets the minimum health for automatically restoring Shadowform, including in combat. |
| Shield in combat | On | Maintain your missing shield in combat whenever Weakened Soul permits, regardless of health. Turning it Off leaves emergency and low-health moving shields enabled. |
| Emergency Psychic Scream | Off | Allow fear below your emergency health threshold with at least two combat enemies within 8 yards. Enable only when fleeing enemies will be safe. |
| Automatic Holy Nova | Off | Allow Nova in the moving-action list with at least two combat enemies within 10 yards, outside Shadowform and above the emergency health floor. Requires AoE and passes the Holy Nova enemy safety checks below. |

**Shadow Word: Death** has its own settings section:

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Enemy health limit (HP) | 300 HP (0–5000) | Allow Death at or below this remaining enemy HP. Set to 0 to disable this condition. |
| Use below 20% (Early Demise) | Off | Independently allow Death below 20% enemy health, even above the absolute limit or when that limit is 0. Enable deliberately for Early Demise builds; this does not detect the talent. |
| Minimum player health percent | 40% (31–100%) | Both Death modes require your health at or above this and the emergency threshold, and strictly above 30%. |

Death is the first damage priority after healing. In combat, hover a living,
uncontrolled enemy already in combat to execute it before your selected target.
Both use the Death settings above. Bind Death for mouseover to use this.
To disable
automatic Death, set the enemy HP limit to 0 **and** leave the under-20% toggle Off.
A failed kill costs 30% of maximum health; these checks do not predict incoming
damage, so they cannot guarantee survival.

### Priest Dungeon Heal

Select **Priest Dungeon Heal** at any level. After upgrading from an older healer,
reselect the renamed file and check your saved thresholds. You can keep the boss
targeted. Automatic healing selects injured members, including you, and uses
Lesser Heal as an early fallback. Verify bindings for yourself and other members.

Shield, Renew, Mending and optional Fear Ward use the reported tank role automatically.
A member without that role remains eligible for ordinary party healing. Leave **Mouseover healing** off for
automatic triage. Enable it only to give a hovered friendly frame priority over
routine healing after emergency checks.

#### Fresh level-60 starting build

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
for stacked injuries, including while moving. Prayer of Mending takes 31 points
in Holy and is available to other builds that learn it. Soul Warding still
respects the target's Weakened Soul lockout. Let useful Penance ticks finish, reserve Flash
Heal for speed, and alternate useful heals for Litany rather than adding casts
just for its refund. With Holy Binding, Flash Heal on another member also heals
you for 50% of the healing done.

**Healing controls:**

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Mouseover healing | Off | Allow direct heals, including Penance, on a living friendly unit frame within 40 yards. Emergency healing runs first. Mouseover uses the routine per-spell thresholds. |
| Routine party Renew | Off | Enable general stationary party Renew and later moving top-ups. Does not disable tank Renew or the earlier moving rescue Renew. |
| Holy Binding talented | On | Turn off if you lack the talent. When you and another member both need routine Flash Heal, prefer the ally. At the emergency Flash threshold, prefer an ally only if their effective health percentage is at or below yours. Desperate Prayer and your emergency Shield still come first. |
| Emergency support health percent | 35% (10–60%) | Shadowform cancellation checks current health within 40 yards. The low-mana Holy Nova count uses effective health. |
| Emergency Flash Heal interrupts slow heals | On | Let emergency self/member Flash Heal interrupt Heal or Lesser Heal when its emergency health condition passes. Off restores the previous protection for those casts. Channel protection and other interruption rules remain unchanged. |
| Desperate Prayer health percent | 35% (0–100%) | Your health threshold for self-rescue with Desperate Prayer. |
| Emergency Power Word Shield health percent | 35% (0–100%) | Rescue shield threshold, respecting existing shields and Weakened Soul. |
| Emergency Flash Heal health percent | 35% (0–100%) | High-priority Flash Heal threshold. |
| Emergency Heal health percent | 35% (0–100%) | High-priority Heal threshold. |
| Emergency Lesser Heal health percent | 35% (0–100%) | High-priority Lesser Heal fallback threshold. |
| Tank Divine Grace health percent | 35% (0–50%) | Rescue a detected tank within 40 yards when effective health is below this setting and current health is below 50%. With no eligible tank, healing continues to the next action. |
| Emergency Penance health percent | 35% (0–100%) | High-priority stationary Penance threshold. |
| Penance health percent | 75% (0–100%) | Routine stationary Penance threshold, also used for mouseover. |
| Flash Heal health percent | 45% (20–90%) | Routine stationary Flash Heal threshold, including mouseover, at any mana level that can pay for the cast. |
| Greater Heal health percent | 65% (0–100%) | Routine stationary Greater Heal threshold, also used for mouseover. |
| Heal health percent | 80% (40–95%) | Routine stationary Heal threshold, also used for mouseover. |
| Lesser Heal health percent | 75% (0–100%) | Routine stationary Lesser Heal fallback threshold, also used for mouseover. |
| Use Lesser Heal | On | Turn off at 60 to skip Lesser Heal for yourself, other members and mouseover, including emergencies. Keep it on while Lesser Heal is your only direct heal. |
| Renew health percent | 90% (50–100%) | Missing Renew threshold for tank upkeep and optional stationary party Renew. Below the mana floor, tank upkeep also requires effective health below the moving priority Renew setting. |
| Tank shield health percent | 90% (50–100%) | Shield the tank in combat below this raw health when Shield and Weakened Soul are absent. Below the mana floor, upkeep also requires movement and effective health below the moving priority Renew setting. Emergency Shield has its own rule. |
| Non-tank shield health percent | 80% (0–100%) | Shield an injured DPS or healer, including yourself, in combat when current and effective health are both below this setting and mana meets the conservation floor. An existing Shield or Weakened Soul from any priest blocks the cast. Set to 0 for emergency-only shielding on non-tanks. |
| Prayer of Healing health percent | 70% (40–95%) | While stationary, check yourself first as the centre when enough members within 40 yards are below this effective health. Use available healing Inner Focus in combat or pay for Prayer when affordable. |
| Holy Nova injured-member health percent | 70% (0–100%) | With Automatic Holy Nova on, count injured members within 10 yards in combat. Below the mana floor, the required count must also be below the emergency support threshold. While moving, eligible Nova precedes rescue Renew. |
| Prayer of Mending maximum health percent | 100% (0–100%) | Tank upkeep allows Mending on cooldown at or below this health. Requires combat and the mana floor. |
| Moving priority Renew health percent | 70% (0–100%) | Apply missing rescue Renew while moving below this effective health. Also limits low-mana tank Renew and moving tank Shield. |
| Moving top-up Renew health percent | 80% (0–100%) | Later moving Renew top-ups below this health; requires routine party Renew and the mana floor. Can run between pulls. |
| Group heal injured members | 3 (2–5) | Required injured-member count for both Prayer of Healing and automatic Holy Nova. |

Healing thresholds use **below**, except Mending's **at or below**. Where a
strict-below threshold allows 0, that disables its trigger, not every other use
of the same spell. Mending's health limit is not an Off toggle.
Emergency and routine settings are separate because emergency actions run earlier
and may interrupt casts. The current channel guard delays automatic rescue during
Penance.

Routine direct-heal order is Penance, Flash Heal, Greater Heal, Heal, then Lesser
Heal. Lower the routine Flash Heal threshold to reserve it for deeper injuries.
While stationary, routine Shield comes after eligible group heals and before
routine Penance, Flash Heal and Greater Heal. While moving, routine Shield comes after eligible Holy Nova
and before rescue Renew. Both paths shield the lowest-current-health eligible member.
Tank Mending follows the direct heals while stationary.

Automatic Holy Nova in Solo Levelling and Dungeon Heal requires AoE to be on.
It skips if any detected enemy within 10 yards is idle. When enemies are nearby,
recognized crowd control on visible enemy nameplates also blocks Nova. Nameplate
checks can see farther than Nova's radius.

**Mana, damage, buffs and utility:**

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Conserve below mana percent | 30% (0–50%) | Limits Nova and tank upkeep to the cases described above. Defers Mending, optional party Renew and moving top-ups. In combat, also defers Inner Fire and Fear Ward. Direct heals, Prayer of Healing and moving rescue Renew stay eligible. |
| Mana-spending damage | Off | Allow Death, Pain and Smite when group health and mana permit. |
| Shadow Word Pain minimum target life (seconds) | 9 (0–30) | Skip optional Pain below this estimate. Set to 0 to use the existing health and mana rules alone. |
| Shadow Word: Death enemy health limit (HP) | 300 HP (0–5000) | With mana-spending damage enabled, try Death before Pain and Smite when the selected enemy is in combat and at or below this remaining HP. Requires your current health above 50%. Enter 0 to disable Death. |
| DPS minimum group health percent | 90% (0–100%) | You and living members within 40 yards must meet this threshold on current HP for Death, Pain, Smite, a new wand attack, an enemy purge or an in-combat Fear Ward. Hostile actions skip recognized crowd control. An active wand attack continues under the client's usual rules. |
| DPS minimum mana percent | 60% (50–100%) | Mana to keep after Death, Pain, Smite or an enemy Dispel Magic. Wand filler has no mana requirement. |
| Prefer wand filler | Off | Skip Smite and allow wand filler even with mana-spending damage off. |
| Automatic healing Inner Focus | On | In combat, prepare Inner Focus immediately before a qualifying Prayer of Healing or Greater Heal. Turning it off leaves both heals available at their normal mana cost. |
| Automatic Fade when holding threat | On | Allow Fade in combat when target threat is at least 3 or maximum nameplate threat is at least 2. |
| Maintain party buffs | On | Buff nearby allies with Fortitude, Divine Spirit and enabled Shadow Protection while out of combat. Use group Prayers when they save mana. Turn off for self-buffing only. |
| Maintain tank Fear Ward | Off | Apply a missing Ward to a detected tank within 30 yards before pulls. During combat, refresh it when group health and mana meet the configured thresholds. |
| Automatic dispels | On | Cleanse listed friendly debuffs and allow eligible enemy magic purges. Listed Magic on tanks comes first. While moving, a listed cleanse can precede routine shields, Holy Nova and Renew when nobody in healing range is below the emergency support threshold. |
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
   the remaining heals. This build has Holy Nova and lacks Prayer of Mending.
   When several members are injured, also verify Prayer of Healing's actual recipients.

### Priest Holy Raid Heal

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
Inner Focus can prepare Prayer of Healing or Greater Heal. The experimental
Greater Heal cancellation assumes focus stays on the ally receiving the heal.
Turn it off for manual healing on a different recipient, including a friendly NPC.

| Setting | Default (range) | What it controls |
| --- | --- | --- |
| Emergency instants below health | 35% (0–50%) | Desperate Prayer on yourself, Divine Grace on an eligible ally and emergency Power Word: Shield. Shield requires both current and effective health below this threshold, with neither an existing Shield nor Weakened Soul. |
| Divine Grace — Tanks Only | On | Reserve Divine Grace for tanks. Turn off to try another ally if no tank qualifies. The recipient must be someone other than you, within 40 yards, below 50% actual HP and below the emergency effective HP threshold. |
| Flash Heal below effective health | 50% (0–75%) | Stationary spot heal. During widespread injury with nobody critical, try Mending and Prayer of Healing first. If those are unavailable, resume spot healing. |
| Holy Binding ally Flash Heal | 65% (0–90%) | Flash Heal an injured ally when both of you are below this value. Set to zero if you lack Holy Binding. |
| Widespread raid damage | 75% (0–100%) | At least three members within 40 yards and at least half the living raid must be below this effective HP. Enables stationary Prayer of Healing and raid targeting for subsequent Mending casts. Set to zero to disable this rule. |
| Greater Heal below effective health | 50% (0–95%) | At the defaults, Flash Heal takes priority whenever both can cast. Raise Greater Heal above the Flash Heal threshold to allow routine stationary casts in the gap. |
| Cancel Greater Heal on recovery (experimental) | On | In combat, stop Greater Heal when your living friendly focus and you are both at 95% actual HP or higher and neither has a healing absorb. The first 0.3 seconds give focus time to update, and the final 0.3 seconds are reserved for the cast to land. Requiring your own recovery protects self-heals when focus still points at a previous ally. Incoming heals alone cannot trigger this check. |
| Tank Renew below effective health | 90% (0–100%) | Apply your missing Renew to an injured tank in combat. |
| Stationary non-tank Renew below effective health | 85% (0–100%) | Apply your own missing Renew to an injured non-tank. Renew can precede a routine direct heal for one isolated injury. Another Priest's Renew can tick alongside yours. |
| Moving Renew below effective health | 65% (0–90%) | Apply your missing Renew to an injured member while moving. Members below the Flash Heal threshold get this check before Prayer of Mending. |
| Maintain raid buffs | On | Maintain Fortitude and Divine Spirit between pulls. Use raid Prayers when they save mana. Inner Fire also refreshes between pulls. |
| Maintain Shadow Protection | Off | Maintain Shadow Protection between pulls. With raid buffs on, also buff nearby members and use Prayer of Shadow Protection when it saves mana. |
| Maintain tank Fear Ward | Off | Ward a tank within 30 yards only when that tank has no Fear Ward from any Priest. In combat, requires at least 30% mana and at least 90% current HP on every living member within 40 yards. |
| Fear Ward and Mending tank | Automatic | Prayer of Mending tries the selected tank first and falls back if unavailable. Fear Ward is reserved for that tank while assigned and skips them if already warded or beyond 30 yards. |
| Allow wand fallback | On | Equip a wand and bind your selected-target Shoot macro to One Button Assist. After all healing and utility, start wanding a selected enemy in combat within 30 yards while stationary. The profile skips recognized crowd control and an already-active wand. |
| Automatic dispels | On | Cleanse within 30 yards. On Bandalar, free a rooted Heaven's Wrath carrier before shielding them. If a different member is critical, try emergency rescue first. Tanks have priority for other listed Magic. |
| Only dispel listed effects | On | Turn off to also cleanse unlisted Magic and Disease. In either mode, manually dispel Arcane Bloom and Anara's Marks and Fires after the carrier moves clear. Manually cure Mycosis once the carrier reaches the agreed spot. |

### Priest Shadow Dungeon DPS

For a fresh level 60 running five-player dungeons, use **13 Discipline / 0 Holy / 38 Shadow**.
Spirit Tap helps between trash kills, Meditation supports casting through longer
fights, and Silence gives your group another interrupt. This allocation trades
the second point of Shadow Reach for Silence.

| Tree | Talent allocation |
| --- | --- |
| Discipline (13) | Twin Disciplines 5/5, Silent Resolve 3/3, Mental Strength 2/5, Meditation 3/3 |
| Shadow (38) | Shadow Focus 5/5, Spirit Tap 5/5, Improved Shadow Word: Pain 2/2, Shadow Reach 1/2, Improved Mind Blast 4/5, Mind Flay 1/1, Improved Mind Flay 2/2, Dark Inspiration 5/5, Vampiric Embrace 1/1, Shadow Weaving 3/3, Silence 1/1, Devouring Contagion 2/2, Darkness 5/5, Shadowform 1/1 |

Select the boss or the tank's kill target. Once that enemy is in combat, the
profile can start damage even before you have threat. The profile prepares
Shadowform between pulls. If you leave form to heal in combat, re-enter it
manually when ready to resume damage.
Fortitude and Divine Spirit use member bindings between pulls. Once the target
is engaged, use Death first if eligible. Otherwise Mind Blast opens if you can finish the cast. A coordinated pre-cast
before the pull is manual.

**AoE** enables automatic mouseover Pain and Death. Plague is eligible on your
selected target with either AoE setting. Devouring Contagion can spread an
active Plague when its host dies, even with AoE off.

Death checks an eligible mouseover first, then the selected enemy. Hover a fleeing
enemy fighting your party to execute it while keeping the boss selected. Otherwise,
maintain Pain and Plague on the kill target and cast Mind Blast when ready.
Mouseover Pain can cover a second engaged enemy. Maintain
Vampiric Embrace on the kill target and fill stationary gaps with full Mind Flay
channels. With **Allow wand fallback** on, the wand goes after damage spells. Fade handles high threat.

| Setting | Default | When to adjust it |
| --- | --- | --- |
| Enemy health limit (HP) | 300 HP (0–5000) | Allow Death at or below this much remaining enemy health. Set to 0 to disable the absolute HP rule. |
| Use below 20% (Early Demise) | Off | Also allow Death strictly below 20% enemy health, including when the absolute limit is 0. Enable for the talent. Both execute rules require the priest’s health floor. |
| Minimum priest health percent for Death | 50% (50–100%) | Death requires your current health to be above 50% and at least the selected minimum. A failed kill from 51% leaves 21% before other damage. Raise the minimum for heavy incoming damage. |
| Mouseover Pain and Death in AoE | On | With AoE on, hover an uncontrolled enemy fighting your party to execute it under your Death settings or apply or refresh Pain. Bind each spell for mouseover. |
| Shadow Word Pain minimum target life (seconds) | 9 (0–30) | Check the selected or hovered enemy’s own estimate before applying Pain. |
| Devouring Plague minimum target life (seconds) | 0 (0–30) | Raise to skip short-lived targets. Leave at 0 to allow Devouring Contagion to spread Plague from a dying enemy. |
| Maintain party buffs | On | Buff nearby allies between pulls with Fortitude, Divine Spirit and enabled Shadow Protection. Turn off for self-buffing only. |
| Maintain Shadow Protection | Off | Maintain Shadow Protection between pulls on yourself and, with party buffs enabled, on allies. |
| Interrupt with Silence | Off | Leave off for assigned manual kicks. Enable to interrupt the selected enemy's first eligible cast, including during Mind Flay. |

### Shared controls and bindings

**Use time-to-die estimates** defaults On under **Damage** in Levelling, Dungeon
Heal and Shadow Dungeon DPS.
Turn it off to bypass every enemy lifetime check. It covers Pain and Plague in
Solo Levelling, optional damage from Pain in Dungeon Heal, and Pain, Plague,
Mind Blast and Mind Flay in Shadow Dungeon DPS.

Shadow Word: Pain and Devouring Plague are eligible when missing or when
less than two seconds remain. The spell still needs to be off cooldown and
pass its target, mana and lifetime checks. With estimates enabled, the DoT
checks accept the cutoff or a non-positive value. A slider of 0 disables its own
cutoff. Shadow Dungeon DPS requires an estimate longer than Mind Blast's cast
time or Mind Flay's tick time for those spells.

**Utility > Automatic dispels** defaults On in all four profiles. Friendly
automatic dispels default to listed debuffs on you or a group member within
30 yards.

- **Magic** covers Polymorph, Fear, Hammer of Justice and Freezing Trap variants.
- **Disease** covers Diseased Spit, Volatile Infection and Cadaver Worms.
  Raid Heal uses Cure Disease in both modes so later ticks of its own automatic
  casts cannot remove a newly applied Mycosis. The other profiles
  try Abolish Disease first. An active Abolish Disease from any Priest suppresses
  both disease casts on that member.

Raid Heal also recognises Bandalar's Entangling Roots (1250381), the Battalion's
Fel Kindling (1290729), Minderel's Lucent Beam (1300821), and Lady Starsong's
Moonfire (1280468) on Council of Thorns. A member with Arcane Bloom (1313330)
or an Anara Mark or Fire is excluded from automatic Magic dispels, even with
another listed Magic effect. Mycosis (1258971) excludes its carrier from
automatic disease cures. An Abolish Disease already on that player can still tick.

Automatic cleansing waits for current casts and channels to finish. The list
chooses who to cast on. The game chooses which effects the spell removes if
that member has several debuffs.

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
| Allow wand fallback | On | Equip a wand and bind a selected-target Shoot macro to **One Button Assist**. If you use that key for another action, turn this off and leave **Prefer wand filler** off where available. Filler can start within 30 yards while you and the selected enemy are in combat. Dungeon Heal also checks its group-health threshold and can wand with mana-spending damage off. |
| Wand mouseover totems | On | Requires a wand and the **Mind Vision @mouseover** macro below. Turn this off if you use that binding to cast Mind Vision. A living, attackable enemy totem within 30 yards takes priority over healing and damage. Outside combat, the shot can start a pull if Auto Combat is enabled. |

For totems, keep the **Mind Vision @mouseover** binding and use this cast line in its macro.

```text
/cast [@mouseover,harm,nodead] Shoot
```

Both wand actions wait until you are stationary, between casts and channels,
and the wand is idle. The first shot from the Mind Vision binding hits the
hovered unit. Subsequent automatic shots can follow your selected enemy.

A missing-keybind message is a setup issue to investigate,
not something a higher health threshold fixes.

## Release status

Current release **1.2.0** was finalized on 21 November 2026. See `CHANGELOG.md` for changes by profile.

Static validation does not certify in-game behaviour. Verify self/member healing
bindings, emergency response during channels and Prayer of Healing recipient
coverage before relying on these profiles in difficult content.

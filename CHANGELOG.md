# Changelog

All notable changes to **Alec's Cats!** will be documented in this file.

## 2.3.0 - Update 8 Support - 2026-12-08

Supports Hytale 0.7 and Hytale 0.8 (Update 8). Requires Alec's Tamework `>=5.10.0 <7.0.0`: Tamework 5.x on Hytale 0.7, Tamework 6.x on Hytale 0.8. Hytale 0.6 is no longer supported.

- On Hytale 0.8, the Cat Box Cart no longer stops the server from starting.

## 2.2.0 - Companion Inspect - 2026-11-10

- Requires Alec's Tamework! 5.10.0 or newer.
- Pet cats support Tamework's Companion Inspect: **Pet** is a button on the panel. With Inspect chosen for F, F with an empty hand opens Companion Inspect instead of petting; use its **Pet** button.
- Reviving a dead pet cat from the companion panel now costs 50 Life Essence. The essence is taken when you confirm the revive and given back if the revive fails. The 20-minute wait after death is unchanged.

## 2.1.0 - Leveling and Talents - 2026-10-22

Supports Hytale 0.6.7 and later in Update 6, and Hytale 0.7. Requires Alec's Tamework `>=5.4.0 <6.0.0`; update Tamework first.

- Pet cats now gain XP and level up, to a maximum of level 30. Each level gives a little more health and speed and one talent point.
- Cats gain XP from being fed, breeding, fighting, playing with the Cat Teaser Wand or a Cat Yarn Ball, and using a Cat Bed, Cat Scratching Post, or Cat Tower.
- Added a 30-talent tree with three branches: Housecat (happiness and needs), Mouser (speed, damage, and toughness), and Pedigree (breeding and mutations). Open it from the Cat Treat Bag's companion panel.
- Each branch ends in a final talent that needs level 12. Lap Cat makes the cat purr near its owner and give a short health regeneration buff. Gift Giver makes the cat bring its owner a small gift now and then. Show Cat raises the chance of trait, coat, and eye mutations in kittens.
- Talent names and descriptions are translated in every supported language.
- Cats now step around when they turn on the spot, instead of spinning in place.
- Pet cats no longer drift away while wandering. Their wander area now moves only when you take them out of Follow, Hold, or a move command, not every time they nap, eat, drink, or fight, so they stay near where you told them to wander.
- When you tell a following cat to wander, its wander area now centers on where you stand, as long as you are within 16 blocks, instead of on the spot where it stopped.
- Pet cats that wander into water walk back toward their wander area and no longer settle or sleep underwater. They can still breathe underwater, so they can reach water to drink and follow you through it.
- Added the Cat Litter Box. Now and then an idle pet cat steps in, digs a spot, squats, and kicks litter back over it, then gains a little happiness and XP. Each cat uses it at most once every 15 to 25 minutes. It is crafted at a Tier 2 Workbench in the Tinkering tab, or in the Cats tab of the Animal Husbandry Workbench when that mod is installed, and is translated in every supported language.

## 2.0.2 - Hytale 0.7 Compatibility Hotfix - 2026-10-13

### Changed

- Expanded declared Hytale server compatibility to `>=0.6.7 <0.8.0`, allowing stable Hytale 0.7 while retaining the existing minimum version.

## 2.0.1 - Treat Bag Shortcuts on Update 7 - 2026-10-09

- On Hytale Update 7, the E and R shortcuts on the Cat Treat Bag keep working. The Update 7 client only sends those keys with a weapon in hand, so the bag counts as a weapon there. Nothing changes on Update 6.

## 2.0.0 - Cat Enrichment - 2026-10-07

- Updated the required Alec's Tamework dependency to `>=5.2.0 <6.0.0` and the required Hytale server version to `>=0.6.7 <0.7.0`. Install Tamework 5.2.0 or newer before updating Cats, and follow Tamework's 5.0 upgrade notes if the world still runs Tamework 4.x.
- Added the Cat Bed. Idle pet cats walk onto it, lie down, and nap.
- Added the Cat Scratching Post. Idle pet cats rear up and scratch it.
- Added the Cat Tower, two blocks wide and two tall. Idle pet cats leap onto the top perch and sit there, and scratch its post. It replaces the unused placeholder tower model.
- Added the Cat Bowl, which holds food or water like Tamework's feed trough. Put raw fish or Tamework Carnivore Kibble in it, or right-click it with a filled water bucket or tankard. Hungry and thirsty cats walk over to it, and the bowl shows what it holds and how full it is.
- Added the Cat Yarn Ball. Throw it and idle pet cats chase it, swat it, and now and then back off and pounce on it. It rolls away each time a cat bats it. Press Use on the ball to pick it up.
- The Cat Teaser Wand is no longer a prototype. It has a crafting recipe, and cats gain happiness from playing with it, at most once every few minutes per cat.
- Cats gain a little happiness after a nap in a bed, a scratch, time on a tower perch, or play with a yarn ball. They rest between activities and stop when given a command or when they need food, water, or sleep.
- Pet cats now treat the spot where they are told to idle or hold as their new home area, so a cat that followed you somewhere no longer runs back to where it used to wander.
- The Cat Treat Bag now supports Tamework's command hotswap keys (Q, E, and R), like other command items.
- Added a Cat Playhouse prefab (`AlecsCats/Cat_Playhouse/AlecsCats_Cat_Playhouse_001`): an open-fronted cottage and fenced garden with every cat furniture piece placed, plus a chest holding yarn balls, a teaser wand, a treat bag, raw fish, and a bucket. Paste it with the creative prefab tools.
- All new items are crafted at a Tier 2 Workbench in the Tinkering tab and are translated in every supported language.
- With Alec's Animal Husbandry installed, the Alec's Cats recipes move to a new Cats tab on the Animal Husbandry Workbench. Without it, they stay at the Tier 2 Workbench. Catnip Seeds stay at the Farmer's Workbench either way.

## 1.14.0 - Cat Animation Rework - 2026-10-05

- Reworked the cat lie-down, wake, and stand-up animations so they move smoothly between standing, sleeping, and sitting, with the front end settling first, the head and tail following, and a small settle at the end.
- Replaced the search, alerted, and curious animations that were ported from other animals with cat-specific ones: cats now scent the air and ground while searching, stand tall with a raised quivering tail when alerted, and tilt their head while sniffing when curious.

## 1.13.1 - Cat Teaser Wand Hotfix - 2026-09-16

- Fixed NPC loading errors introduced in 1.13.0 by the Cat Teaser Wand reaction instructions.

## 1.13.0 - Tamework 4, Cat Play, and Localization - 2026-09-14

- Updated the required Alec's Tamework dependency to `>=4.0.0 <5.0.0`. Install Tamework 4.0.0 or newer in the 4.x line before updating Cats.
- Localized cat items, commands, interaction states, traits, happiness bands, and appearance labels. Added French Canadian language support.
- Added a Cat Teaser Wand prototype: hold it to attract nearby idle owned cats, then hold Use for harmless swats and physical pounces in front of you. Cats back away and pause before hopping toward the feather; releasing Use cancels the preparation. Cats lose interest shortly after Use ends, and commands or urgent needs interrupt play. Available in Creative inventory without a crafting recipe.
- Moved companion icon variants into shared dynamic icon assets used by capture items and both command panels in Tamework 4.0.0.
- Pet cats now accept the Animal Husbandry Follow Close state while reusing the existing follow behavior and passive-state handling.

## 1.12.6 - Beacon telemetry descriptor migration - 2026-09-01

### Changed

- Moved the passive telemetry descriptor to Beacon's `Server/Beacon/project.json` contract.
- Updated the current telemetry guidance to link to Beacon.

## 1.12.5 - Wild Cat Targeting Hotfix - 2026-08-31

### Fixed
- Wild cats now hunt only NPCs in Hytale's `Critters` group without provocation. Harmless livestock, including tamed sheep, no longer triggers their threat response.

## 1.12.4 - Stable 0.6 Compatibility Hotfix - 2026-08-27

### Changed
- Expanded declared Hytale Server compatibility to `>=0.5.0 <0.7.0`.

## 1.12.3 - Wild Cat Curiosity Polish - 2026-07-05

### Changed
- Wild cats now keep fleeing when chased and only switch to combat after combat damage, while players holding raw fish can draw them in curiously.
- Wild cat curiosity now uses a cat-specific sniffing animation instead of the search head-turn animation.
- Moved the telemetry descriptor to `Server/Telemetry/project.json`, updated it to the current stats descriptor schema, and removed dev endpoint overrides so Alec's Telemetry uses its default hosted endpoint.

## 1.12.2 - Taming RoleParam Precision Fix - 2026-06-19

### Fixed
- Taming wild longhair, shorthair, and bobtail cats now preserves the matching pet body role through Tamework `RoleParam` resolution instead of falling back to the mediumhair pet role.

## 1.12.1 - Needs Feedback Polish - 2026-06-16

### Changed
- Updated pet cat needs seeking to use Tamework's current preflighted resource seek system, with cat-sized trough spacing and repeated food/water consumption before returning to idle.
- Pet cats now show food and water thought bubbles when hunger or thirst drops to 25% or lower.
- Updated the required Alec's Tamework dependency to `2.14.x` for the current needs seek behavior.

## 1.12.0 - Cat Furniture + Catnip Crafting - 2026-06-07

### Added
- Added a 256x256 in-game icon for the Cats asset pack.
- Added Cat Cardboard Box and Large Cat Cardboard Box furniture with generated icons, custom models, open/close animations, placement interactions, and block-state wiring.
- Cat Cardboard Boxes can now be crafted from Plant Fiber and Catnip Plant at a Tier 2 Workbench in the Tinkering tab.
- Open Cat Cardboard Boxes now use a roomier wall-and-floor hitbox so the interior is open, and idle pet cats seek open boxes to sit inside.
- Added Catnip Plant crop, seed, drop, item, model, texture, and localization assets.
- Added Cat Box Cart vehicle/item definitions with a generated icon, model assets, hitbox, and mount interaction.

### Changed
- Large Cat Cardboard Boxes now place as the large open box variant and use a matching open-top hitbox for cat box behavior.
- Cat Cardboard Boxes and Large Cat Cardboard Boxes now use their open-top hitboxes while closed so cats are not trapped in a full-block collision volume.
- Cat box use feedback now uses subtle heart particles.
- Cats sitting in open cardboard boxes now keep a neutral head pose instead of watching the floor-position box target.
- Cats sitting in open cardboard boxes now explicitly stop moving instead of sliding while the sit animation plays.
- Cats sitting in open cardboard boxes now explicitly clear stale head tracking from the box approach.
- Cats now use tighter box-entry and near-zero seek tolerances so they approach the cardboard box center more precisely before sitting.
- Cats now only seek cardboard boxes that are in the open block state, so closed boxes are ignored even though they keep open-top collision.
- Cat command item crafting now uses Catnip Flowers and reduced raw fish/wildmeat costs.
- Documented the full 1,216 body type, coat, and eye appearance combinations in the README.
- Updated `manifest.json` version to `1.12.0`.

## 1.11.1 - Update 5 Compatibility - 2026-05-26

### Changed
- Updated release metadata for Hytale server `0.5.0`, Alec's Tamework `2.11.x`, and manifest version `1.11.1`.

## 1.11.0 - Collar Icons + Blue Point Cats + Attachment tooltips - 2026-05-21

### Added
- Added Celly's Blue Birman / Blue Point coat variant, with shorthair and longhair spawn weighting plus model definitions for every cat body type.
- Added readable Tamework attachment display labels for cat coat and eye attachments.
- Enabled Tamework gender-aware breeding for cats, requiring different-gender pairs when breeding gender support is enabled.
- Added grouped Cat Collar icon overrides for every body type and coat

### Changed
- Updated CurseForge publishing to upload changelogs as HTML.

## 1.10.0 - Longhair Polish + Texture Refresh - 2026-05-19

### Added
- longhair cats
- Added wild longhair cat spawns to Zone 3 forests and tundra.
- Bobtail face floofs

### Changed
- Refreshed cat model geometry and attachment layouts across mediumhair, longhair, shorthair, and bobtail cats.
- Corrected the bobtail Dark Gray Tabby coat attachment weight.

## 1.9.0 - Body Types + Eye Variants - 2026-05-13

### Added
- Wired mediumhair, longhair, shorthair, and bobtail cat body roles into Tamework companion, interaction, command, spawner, needs, happiness, trait, and breeding configs.
- Cat breeding now uses Tamework parent-line role inheritance so offspring can inherit either parent's body role, with a rare body-role mutation chance.
- Added separate randomized eye attachments for cat appearances.
- Added a new orange-yellow odd-eye variant.
- Added a Tamework attachment migration config that maps pre-1.9.0 coat selections to matching original eyes for existing cats.
- Cat breeding can now inherit eye selections from parents independently from coat selections.

### Changed
- Updated the required Alec's Tamework dependency to `2.10.x` for parent-line breeding role inheritance and attachment migration support.
- Defined body-type-specific coat and eye weighting for shorthair and bobtail cats.
- Updated wild cat spawn distribution so shorthair and bobtail body types appear in matching world regions.
- Updated `manifest.json` version to `1.9.0`.

## 1.8.2 - Carnivore Kibble + Sit Transition Cleanup - 2026-04-20

### Changed
- Pet cats now accept Tamework Carnivore Kibble for hand-feeding and nearby-container hunger refills, with the same generic-feed happiness penalty used for Animal Husbandry predators.
- Updated the required Alec's Tamework dependency to `2.8.x` to match Carnivore Kibble support.
- Updated `manifest.json` version to `1.8.2`.

### Fixed
- Pet cats now clear their wander sit posture before command-driven follow/defend/move transitions so interrupted idle sits no longer slide across the ground.

## 1.8.1 - Spawner Icon Correction - 2026-04-13
### Fixed
- Replaced the four newly added coat override spawner icons with proper generated icon assets for Snowshoe, Cream Semi-Tabby, Dark Gray Tabby, and Siamese.

### Changed
- Updated `manifest.json` version to `1.8.1`.

## 1.8.0 - Additional Coat Variants - 2026-04-12
### Added
- Added four new cat appearance variants: Snowshoe, Cream Semi-Tabby, Dark Gray Tabby, and Siamese.
- Added generated coat icons for the new variants so captured/spawned cats keep distinct item visuals.

### Changed
- Updated `Server/Models/Pets/Cat/Cat.json` and `Server/Tamework/Items/Spawners/ACSpawnCat.json` to include the new coat mappings.
- Updated `manifest.json` version to `1.8.0`.

## 1.7.2 - Catfood Art + Config ID Refactor - 2026-04-02
### Added
- Added `Common/Items/Catfood_Texture.png` and a dedicated generated icon (`Icons/ItemsGenerated/AlecsCats_Command_Item.png`) for the Cat Treat Bag.

### Changed
- Renamed cats Tamework config assets from legacy `Tw*`/`AlecsCats_*` names to `AC*` filenames (`ACInt*`, `ACNeeds*`, `ACHapp*`, `ACTraits*`, `ACBreed*`, `ACComp*`, `ACComm*`).
- Renamed the cat spawner config asset from `AlecsCats_Spawner_Cat` to `ACSpawnCat`, keeping the coat-override spawner mapping for both `Cat` and `Cat_Pet`.
- Updated cat spawner and command item assets to use the new generated coat icon set and removed superseded legacy cat/spawner icon files.
- Tuned item quality and item descriptions for the Cat Treat Bag and Cat Soul Lantern items across localized language packs.
- Updated `manifest.json` version to `1.7.2`.

## 1.7.1 - Celly Variant Pack III - 2026-03-29
### Added
- Added new Black cat, updated Gray Tuxedo, and refreshed Nyxie and Missy appearance variants contributed by Celly(@Excel_Lynt)

### Changed
- Updated `manifest.json` version to `1.7.1`.

## 1.7.0 - Celly Variant Pack II - 2026-03-28
### Added
- Added five new cat appearance variants created by Celly(@Excel_Lynt): Cream, Cream Tuxedo, Gray Tuxedo, Brown Tuxedo, and Light Orange Tabby Tuxedo.

### Changed
- Updated `manifest.json` version to `1.7.0`.

## 1.6.3 - Manual Breed Interaction + Update 4 Compatibility - 2026-03-26
### Added
- Added a dedicated crouch + attractive-item breeding interaction to `AlecsCats_Cat_InteractionConfig`, including item consumption and `Hearts_Subtle` feedback.

### Changed
- Updated `manifest.json` version to `1.6.3`.
- Updated release compatibility metadata to `ServerVersion`/`gameVersions` `2026.03.26-89796e57b`.

## 1.6.2 - Pet Interaction + Attraction Param Alignment - 2026-03-20
### Added
- Added a dedicated pet interaction for `Cat_Pet` when the player has an empty hand and the pet cooldown alarm is unset.
- Added `TwHook_Pet` handling in `Template_Cat_Pet` to trigger pet feedback and set `Pet_Ready`.

### Changed
- Standardized cat food parameter naming from `LovedItems` to `AttractiveItemSet` across cat templates/mobs and interaction references.
- Updated cat feed item tuning in `AlecsCats_Cat_InteractionConfig` (raw fish, wildmeat, chicken with adjusted heal values).
- Added `CooldownSeconds: 1` to the pet custom interaction to reduce rapid repeat triggering.
- Added `TooltipMode: "Additive"` to `AlecsCats_Spawner_Cat`.
- Updated temp cat conversion tame config to read `ItemsParam: "AttractiveItemSet"`.

### Fixed
- Petting no longer leaves cats stuck in looping `Alerted` status animation.

## 1.6.1 - Multi-Texture Variant Pack By Celly(@Excel_Lynt) - 2026-03-18
### Added
- Added four new cat appearance variants created by Celly(@Excel_Lynt): Silver Tabby, Orange Tabby, Brown Tabby, and White.
- Added per-variant cat spawner item icons for both `Cat` and `Cat_Pet` coats (Empty, Missy, Nyxie, SilverTabby, OrangeTabby, BrownTabby, White).

### Changed
- Updated `Cat` model variant texture mappings to load all new variant textures from `Common/NPC/Pets/Cat/Models/Celly(Excel_Lynt)/`.

## 1.6.0 - Silver Tabby - 2026-03-18
### Added
- New Silver Tabby Cat skin created by Excel Lynt has been added

## 1.5.7 - Sleep Wake Origin + Breeding Cooldown Format - 2026-03-14
### Changed
- `Template_Cat_Pet` sleep wake routing now preserves sleep origin: waking returns to `Idle` when sleep started from idle/follow, and returns to `Hold` when sleep started from hold.
- `TwBreedingConfig_AlecsCats_Cat_Pet` now uses `Cooldowns.BaseCooldownMinutes` (instead of seconds) for clearer cooldown tuning, matching the newer Tamework breeding config format.

## 1.5.6 - UpdateChecker + Docs Polish - 2026-03-11
### Added
- Added CurseForge update-check metadata in `manifest.json` (`UpdateChecker.CurseForge = 1432112`) so supported clients can detect newer versions.

### Changed
- Updated `manifest.json` version to `1.5.6`.
- Improved README content clarity and refreshed project shields/badges.

## 1.5.5 - Release Prep Patch - 2026-03-08
### Changed
- Updated `manifest.json` version to `1.5.5`.

## 1.5.4 - Tamework 2.2 Release Alignment - 2026-03-07
### Changed
- Updated `manifest.json` version to `1.5.4`.
- Updated required Tamework dependency to `Alechilles:Alec's Tamework! = 2.2.x`.

### Fixed
- Ensured `manifest.json` `ServerVersion` remains lowercase format for compatibility.

## 1.5.3 - Spawner Left/Right Click - 2026-03-02
### Added
- New cats-scoped Tamework configs for happiness, needs, and breeding:
  - `Server/Tamework/Happiness/TwHappinessConfig_AlecsCats_Cat_Pet.json`
  - `Server/Tamework/Needs/TwNeedsConfig_AlecsCats_Cat_Pet.json`
  - `Server/Tamework/Breeding/TwBreedingConfig_AlecsCats_Cat_Pet.json`
- New cats-scoped trait config:
  - `Server/Tamework/Traits/TwTraitConfig_AlecsCats_Cat_Pet.json`

### Changed
- Cats can now be captured and spawned with both left and right click
- `Template_Cat_Pet` now integrates Tamework needs-seek sensor/action behavior (`NeedsSeekWater`, `NeedsSeekFood`) and breeding pair movement (`BreedPair`) states.
- Added state-transition cleanup so status animations are cleared when moving between hold/sleep/needs and locomotion states.
- `Cat_Pet` now defines flock compatibility (`FlockArray: ["Cat_Pet"]`) so breeding family flocks can form for companion cats.

### Fixed
- `ServerVersion` format in `manifest.json` (Must be lower case)

## 1.5.2 - Cat Wander + Ambient Behavior Polish - 2026-02-23
### Changed
- `Template_Cat_Pet` now uses `Component_Tamework_Instruction_Wander` in `Idle` state, causing pet cats to wander within the template's `WanderRadius`.
- Follow behavior is restored as an explicit `Follow` state using `Component_Tamework_Instruction_Follow_Advanced`; interaction mode cycling, taming state assignment, and command-item `Follow`/`Recall` flows now route to `Follow` instead of `Idle`.
- `Template_Cat_Pet` now maps Hold posture/flavor/sleep parameters into Wander settle behavior, allowing cats to occasionally sit, play flavor idles, and sleep while in wander mode.
- `Template_Cat_Pet` now maps a Wander settle-exit transition (`StandUp` with delay) to avoid cats sliding while still in sit posture when resuming movement.
- Hold posture timing defaults are tuned (`SleepDelayAfterHoldEnterRange`, `SleepDelayAfterLastSleepRange`, `HoldStillWeight`, `HoldStillDurationRange`) so cats spend longer settled between flavor idles.

## 1.5.1 - Cat Treat Bag Crafting Fix - 2026-02-19
### Fixed
- Cat Treat Bag can now be crafted from Tier 2 Workbench

## 1.5.0 - Command Item System + Update 3.1 Compatibility - 2026-02-19
### Added
- New `AlecsCats_Command_Item` (Cat Treat Bag) command tool using Tamework's command system.
- `TwCommandItemConfig` for cats with commands: `Follow`, `Hold`, `Recall`, `Move To Ping`, `Set Home`, `Return Home`, and `Attack Target`.
- Command-item localization keys (`items.AlecsCats_Command_Item.*`) across all supported locales.

### Changed
- `Template_Cat_Pet` now includes `Component_Tamework_Instruction_Command_Move` so command move/home hooks can drive movement behavior.
- Cat command flow now uses Tamework command selection/dispatch pipeline (including radial menu selection and linked-NPC command routing).

### Fixed
- Added missing non-English command-item language lines in locale `server.lang` files.
- Updated manifest `ServerVersion` to `2026.02.19-1A311A592` for latest server compatibility.

## 1.4.3 - Hytale Update 3 Compatibility - 2026-02-17
### Fixed
- Updated manifest for Hytale Update 3.

## 1.4.2 - Tamework Asset/Spawner Updates - 2026-02-15
### Added
- Tamework interaction config assets for cat interactions.
- TwSpawnerConfig asset for cat spawner items.

### Changed
- Updated cat spawner items to use the new Tamework spawner config flow.
- Updated to the latest Tamework asset system (items/particles/sounds resolved from Tamework assets pack).
- Small Lulu texture tweak.

### Removed
- Legacy Tamework_Settings.json and Tamework_Items_Config.json (use TwGlobalConfig and TwSpawnerConfig).
- Soul Lantern visual/audio assets from Alec's Cats (now sourced from Alec's Tamework assets pack).

## 1.4.1 - Tamework Integration and Capture Flow - 2026-02-07
### Changed
- Small tweaks for compatibility with new Tamework follow components.
- Slight progress on Lulu texture.

## 1.4.0 - Tamework Integration and Capture Flow - 2026-02-02
### Added
- Ownership and tamed state stored on NPCs via new Tamework components.
- Attachment preservation when capturing/spawning cats (coat variants persist).
- Damage configuration options (invulnerable to owner (default), all players, or all sources).
- Inventory icons for captured cats change dynamically to match the stored cat's appearance.

### Changed
- Taming flow now uses the new Tamework capture system.
- Interaction logic aligned with Tamework owner/tamed rules (owner-only interaction and capture).
- Merged Cat_Pet logic into Cat logic, using the new IsTamed flag from Tamework, allowing one Cat role to handle both wild and tamed behavior.
- Interaction particles/icons now come from **Alec's Tamework!** assets (client must load the Tamework assets pack).
- Per-world item config overrides load from:
  `<UserData>/Saves/<World>/mods/Alec's Cats!/Tamework_Items_Config.json` (auto-created empty; leave empty to inherit defaults).

### Notes
- Tamework settings control owner damage protection and related rules in `Alec's Cats!/Server/Tamework/`.

## 1.3.0 - Massive Refactor and Sounds - 2026-01-29
### Added
- Dependency on **Alec's Tamework!** for shared tame/follow/hold/defend/sleep components.
- Purring sounds when sleeping.
- Interaction sounds (Hold, Follow, Defend, Feed, PickUp).
- More advanced combat behavior.

### Changed
- Refactored pet and predator cat templates to use Tamework components (IdleFollow, Hold, Sleep).
- Interaction item IDs (spawner empty/filled, food items) parameterized in templates.
- Separation handling adjusted for Hold behavior and componentized flow.
- Sleep/hold transitions and wake behavior aligned between Cat_Pet and Predator_Cat.

### Fixed
- Target reset loops in combat and follow behavior.
- Hold/follow toggling edge cases (sleep/wake flapping, animation sticking).
- Back-off behavior and chase gating to avoid jitter.
- Missing wake/stand transitions causing sliding/idle lockups.
- Pet cat item being held in an odd way.

## 1.2.2 - Taming Fixes - 2026-01-27
- Defend combat behavior improvements and fixes.
- Sliding away from player while in Hold state fixed.

## 1.2.1 - Taming Polish - 2026-01-26
### Added
- Sit animation.
- StandUp animation.

### Changed
- Sleep animation slightly improved.
- Wake and Laydown animations replaced.
- Memories configured (replaced placeholders with real cat memory).

## 1.2.0 - Taming System Additions - 2026-01-25
### Added
- Defend mode (cat follows the player and engages nearby enemies).
- Indicators for changing pet modes when interacting:
  - Paw Print: Follow
  - Hand: Stay
  - Shield: Defend

## 1.1.2 - Localization - 2026-01-23
### Added
- Localization for:
  - ar-SA
  - bn-BD
  - de-DE
  - en-US
  - es-ES
  - fr-FR
  - hi-IN
  - ja-JP
  - pa-IN
  - pt-BR
  - ru-RU
  - zh-CN

### Fixed
- Missing name entry for tamed cats.

## 1.1.1 - Spawning Tweaks - 2026-01-21
Cats were appearing slightly more rarely than intended, so weights were adjusted and Zone 3 forests were added. You are meant to have to search for one, and they shouldn't be everywhere.

### Changed
- Zone 1 Forests:
  - Weight: 1 -> 4
  - Added Flock: Group_Tiny
- Zone 1 Plains:
  - Weight: 2 -> 4
  - Added Flock: Group_Tiny
- Zone 3 Forests:
  - Added with Weight: 5
  - Added with Flock: Group_Tiny

## 1.1.0 - Taming Beta - 2026-01-20
### Added
- Cats can now be tamed.

### Taming process
- Craft a Cat Collar at a Workbench (Tier 2) with 3 Light Leather and 1 Gold Bar.
- Feed a cat a piece of raw fish to make it friendly.
- Use the Cat Collar on the cat to pick it up and tame it permanently.

### Tamed behavior
- Click with the cat in your hand to place it in the world.
- You get the collar back and can use it on the cat again to pick it back up.
- On placement it stays still (default behavior so it doesn't chase you down if you left it somewhere and reloaded your game).
- Interact with the cat without fish or a collar in your hand to tell it to follow.
- Interact again to tell it to stay.
- Interact with the cat with raw fish in your hand to feed the cat and restore its health.

## 1.0.3 - New Cat - 2026-01-17
### Added
- Nyxie (light gray with white spot on chest).

## 1.0.2 Hotfix - 2026-01-17
### Fixed
- Cats sliding after sleeping instead of waking up first.
  - Wake and Laydown animations did not exist.
  - Added placeholder Wake and Laydown animations from Fox to resolve.

## 1.0.1 Hotfix - 2026-01-16
### Fixed
- Jumbled default cat appearance.
  - Hytale update 1 changed the cat model.
  - The mod was referencing a local copy of the texture instead of the base game model.

## 1.0.0 - Initial Release - 2026-01-16
### Added
- Unused cat model, texture, and animations added to the game.
- Behaviors ported from Foxes to new cat behaviors.
- Behaviors slightly changed.
- Second cat texture variant added.
- Spawns added to Plains, Forests, Autumn, and Azure.


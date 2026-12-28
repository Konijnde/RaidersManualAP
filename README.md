# Splatoon Raiders (Manual)
This is a manual implementation for Splatoon Raiders (2026 Nintendo).

# Setup requirements
A Switch 2 with Splatoon Raiders (no save file required), and an Archipelago installation including this apworld. Follow the general setup instructions for Manual.

# Locations
The following are locations:
- Clearing every stage.
- Clearing every Spicy/Super Spicy stage (can be disabled).
- Clearing Buried Ruins stages with each tank.
- Collecting Old Compasses and Briny Scrolls.
The following are NOT locations:
- Upgrades to the hideout ship.
- Developing Gadgets and Gadget Parts.
- Filling out the Hoard.
- Any other purchasable improvements.
- Outfits.
- Arcade ranks.

# Items
The following are items:
- Progressive Radar: allows you to play the next Buried Ruins or Temple stage.
- Progressive Spice: allows you to play Spicy/Super Spicy stages.
- Progressive Weapon Rarity, Progressive Gadget Part Rarity: allows you to use weapons/parts with more stars.
- Progressive Limiter Release: allows you to release the limiter on your tanks.
- Progressive Speed/Power/Tactical Tank: unlocks the respective tank. Further levels allow you to upgrade the tank.
- Gadgets: unlock that gadget to be used.
- Showstoppers: let you use that Showstopper.
- Progressive Buffet Floors: unlocks the next few Bottomless Buffet floors.

# Goal
Your goal is to beat either the Salmonarch or Lord Saltimatum, depending on your goal setting.

# Settings
- Goal can be set to either the Salmonarch or Lord Saltimatum. If the goal is to beat the Salmonarch, all postgame locations and items are disabled.
- Spicy stages can be set to none, only normal Spicy, or Super Spicy, including only those as locations.

# Rules
You may finish the tutorial (Lehlo Island and Erpp Island) without any items. This includes the mandatory Big Man showstopper in one of the early stages (just switch to the Showstopper you started the game with afterward). With this exception, you may only use Showstoppers that you have unlocked. You may only use a tank if you have at least one Progressive Tank item, and you need more copies of that item to be able to upgrade the tank. Gadgets may only be used if you have their items, but you are allowed to develop them at any time for the Hoard bonuses. These rules also apply to the Sampler Dungeons that force you to use a certain gadget. Hideout ship upgrades, gadget part developments and any other purchases can be made at any time without restriction. You may only enter Spicy (and Super Spicy) stages if you have at least 1 (2) Progressive Spice item(s). If (Super) Spicy stages are disabled by your yaml, you may enter them without restriction (for example, to farm more efficiently). You may only release the limiter on your tanks if you have received that many Progressive Limiter Release items. You may use weapons and gadget parts with a number of stars up to the number of their respective Progressive Rarity that you have. There is no restriction on the weapon types you are allowed to use. Each Progressive Radar you find allows you to play the next Buried Ruins or Temple stage (with the exception that Scayl Buried Ruins is playable for free). The postgame Hidden Ruins do not require additional Progressive Radars. Each Progressive Buffet Floors you find allows you to play the next 3 sets of three Bottomless Buffet floors.

There are more logical constraints in place to prevent the game from expecting you to clear levels with too little power. The logic expects you to have at least some beatable Sampler Dungeons, usable Gadgets, Limiter Releases and Progressive Rarity depending on the level of the stage. Additionally, for very high-level stages, the logic expects you to have at least one tank fully upgraded with three gadgets usable. These requirements are intended to be "soft", that is, you are allowed to go out of logic to ignore them. When the next Stable Manual release comes out, glitch logic will be added to reflect this.

# Notes
If you would like to play this in a sync game, do not set the goal to Lord Saltimatum as this takes a very long time due to all the farming required. You should also consider disabling Spicy stages entirely to save even more time.

# Breachline  ·  Roblox V1

**[Play Breachline on Roblox](https://www.roblox.com/games/114059110739793/Breachline)**　·　Ages 16+　·　Content May Vary　·　[Asset credits](CREDITS.md)

![Neon Row at night, from the player's first-person view](gallery/neon-row.jpg)

Take the elevator to a rooftop, peek through a shutter or slide across an ice bridge. Breachline is a first-person arena shooter for up to eight players. Every arena changes how you move and where you can safely take a fight.

## Start a match

Choose **VS Bot** to practice on Easy, Medium or Hard. For multiplayer, select **Host Match** or **Find a Room** on the same Roblox server. Choose a map or **Random**, fill open seats with bots if needed, then **Ready Up**. Vote for the next arena after the match.

| Playlist | Win condition |
| --- | --- |
| Elimination · 1v1 to 4v4 | Win five rounds. At the 75-second limit, surviving players and then remaining health decide the round. |
| Free-for-all | First player to 20 eliminations |
| Team deathmatch | First team to 40 eliminations |

## Field guide

| Killhouse | Courtyard |
| --- | --- |
| ![Killhouse gameplay](gallery/killhouse.jpg) | ![Courtyard gameplay](gallery/courtyard.jpg) |
| Open doors and shutters to change sightlines. Watch the opposing conveyors under the steel crossing. | Wade through the fountain at reduced speed or stay dry under the arches. Check the balconies before crossing. |
| **Frostline** | **Volcanic Island** |
| ![Frostline gameplay](gallery/frostline.jpg) | ![Volcanic Island gameplay](gallery/volcanic-island.jpg) |
| Ice carries momentum. Brake early on the bridge to avoid a fatal fall. | Cross lava channels on the planks. Reach the spring to extinguish lingering burns. |

**Neon Row** opens this page. Call either lift and step fully aboard to reach the linked roofs above the night market.

## Controls

| Action | Keyboard and mouse | Controller |
| --- | --- | --- |
| Move / look | WASD / mouse | Left / right stick |
| Aim / fire | Right / left mouse button | Left / right trigger |
| Sprint / auto-run | Left Shift / Caps Lock | L3 / View |
| Jump / crouch or slide / prone | Space / C / Z | A / B / R3 |
| Peek left / right | X / V | Left / right bumper |
| Reload / cycle weapon | R / wheel or T and G | X / Y for next |
| Use / scores / inspect | E / Tab / I | D-pad |

Use **1**, **2** or **3** for rifle, shotgun or sniper. **M** opens the match menu while play continues. On touch, move on the left, look on the right and use the labeled buttons. Drag panels in **Settings → HUD → Edit layout**. Adjust bindings, stick deadzones and aim-down-sights sensitivity in Settings. There is no aim assist.

![Magnified sniper reticle on Frostline](gallery/meridian.jpg)

*All six images are in-engine gameplay captures from Roblox Studio. Camera positions were staged for the V1 visual review.*

## V1 patch notes

- Rebuilt the five Breachline arenas in Roblox with distinct lighting, surface materials, foliage and architectural detail.
- Added animated first-person weapons, a magnified sniper scope with peripheral masking, cosmetic finishes and non-graphic finishers.
- Added a customizable HUD and teammate-only minimap with floor indicators.
- Adapted player avatars to standard combat dimensions and varied bot outfits. Real-money and Robux purchases are disabled.

## Technical overview

Breachline runs natively in Luau. The server manages rooms, validates player actions and resolves movement, hazards, hits and scores. Clients use the same arena plans to draw scenery, animate weapons and present feedback. Standard hitboxes keep accessories out of combat calculations. Incompatible avatars use a blocky fallback.

This repository hosts the player guide and gallery. Game source, place files and development history remain private.

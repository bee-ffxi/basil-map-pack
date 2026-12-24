BASIL MAP PACK 1
Paper-chart maps for Final Fantasy XI, 2048 x 2048

Every map is drawn from the zone's own collision data, so walls, ledges, bridges and shorelines are where the game
has them.


WHAT IS IN IT

basil-wiki-pack-1-2048         720 PNG images. A number at the end of a name is the map's number in the game:
                               ifrits_cauldron_2.png is Map 2.
basil-dats-pack-1-2048         722 DAT files that replace the maps in the game's own map window.
pages.json                     Which image and which DATs belong to which zone and map.

The DATs cover every zone map the game shows. That includes 72 zones Remapster 1.2 does not have, such as Ifrit's
Cauldron, Den of Rancor, Quicksand Caves and Ve'Lugannon Palace. Two kinds of map are left as they are:
- the route charts shown on ferries, airships and barges;
- a few pages the game has but does not use.

Battlefields and other zones without a map in the game have an image only.


INSTALLING THE DATS (ASHITA WITH XIPIVOT)

1. Copy the folder basil-dats-pack-1-2048 into XIPivot's DATs folder, usually <Ashita>\polplugins\DATs.
   The ROM folders must be directly inside it.
2. Open <Ashita>\config\pivot\pivot.ini and add the folder's name under [overlays]:

      [overlays]
      0=basil-dats-pack-1-2048
      1=...your other overlays, renumbered

   When two overlays have the same map, the one with the LOWER number is shown. Give this pack a lower number than
   any other map pack.
3. Restart the game.

To remove the pack, take its line out of pivot.ini and restart. Your game files are never changed.


READING THE MAPS

Pale ground         where you can walk
Darker tan          cliffs, rock and buildings
Faded shapes        the zone's other maps, to show how they connect
Blue-green          water
Red names           exits to the field and dungeons
Brown names         exits to towns, and to places without a type of their own, such as battlefields
Blue names          exits to the residential area
Dull tan paper      zones of the past, [S]
Gray paper          sky and sea zones, Promyvion, Escha and Reisenjima
Purple or red paper Dynamis, Walk of Echoes and Abyssea

The grid is the game's own, A to O and 1 to 15, so positions such as (H-8) match what other players tell you.
The scale bar is in yalms.

Shops, landmarks, home points and survival guides are not marked.


LICENSE

Public domain (CC0 1.0). Use, change and share these maps however you like, in anything, with or without credit.
No permission is needed. The full text is in LICENSE.txt.

This covers what the pack's makers could claim rights to. Final Fantasy XI, its names and its world belong to Square
Enix, and so do the small file headers that the DATs keep because the game needs them.


CREDITS

The look is inspired by Remapster (remapster.com). No artwork from Remapster or from the game is used: the maps are
drawn by a program from the zones' geometry. The positions of the exits come from the LandSandBoat project's data.
This is a fan project and is not affiliated with Square Enix.

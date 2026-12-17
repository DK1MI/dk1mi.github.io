---
title: Doom Mapping: How Maps Are Built
date: 2026-12-03
---

A Doom map is a flat drawing with heights attached: points, lines, the two faces of each line, floor areas and objects. The first half of this book is the theory: what those pieces are, how they are stored in a WAD file, how the engine turns them into a world you can play, and how mappers combine them into doors, lifts, stairs, traps and secrets. The second half is the practice: the two tools almost every mapper uses, SLADE and Ultimate Doom Builder, what each of them can do, and step-by-step recipes for building every feature from the first half with them.

### Updates

**2026-12-17:** Reworked the teleport-in rooms in Chapter 30 after playtesting: returns are now line-to-line teleports (267) with their own exit lines, and the pen gets a fake water surface (242) so the conveyor also carries cacodemons and lost souls. New pitfalls: single return spots, floating monsters, barrels next to pads; and a better test.

**2026-12-15:** Added two techniques against door fights to Chapter 30: teleport-in rooms (a pen of monsters that teleport onto a few pads once the player is inside) and closets in the room's walls that open when the player enters; when to use which, how to build and test them in UDB, and the pitfalls.

**2026-12-13:** Added the practical half (Parts VI to IX): SLADE, Ultimate Doom Builder, a cookbook of recipes (doors, secrets, hurt floors, teleporters, Boom effects, custom textures, level info, music) and a chapter on balancing ammo, health and armour.

## Contents

- [Introduction](#introduction)

**Theory**

- **Part I: The WAD**
  - [Chapter 1: WAD files and lumps](#part-i-chapter-1-wad-files-and-lumps)
  - [Chapter 2: The map lumps](#part-i-chapter-2-the-map-lumps)
  - [Chapter 3: Resource lumps](#part-i-chapter-3-resource-lumps)
- **Part II: Map geometry**
  - [Chapter 4: Vertices, linedefs and sidedefs](#part-ii-chapter-4-vertices-linedefs-and-sidedefs)
  - [Chapter 5: Textures on walls](#part-ii-chapter-5-textures-on-walls)
  - [Chapter 6: Sectors](#part-ii-chapter-6-sectors)
  - [Chapter 7: Things](#part-ii-chapter-7-things)
  - [Chapter 8: The node builder](#part-ii-chapter-8-the-node-builder)
- **Part III: The engine at play**
  - [Chapter 9: The engine at play](#part-iii-chapter-9-the-engine-at-play)
  - [Chapter 10: Actions: specials, triggers and tags](#part-iii-chapter-10-actions-specials-triggers-and-tags)
- **Part IV: Building blocks**
  - [Chapter 11: Doors](#part-iv-chapter-11-doors)
  - [Chapter 12: Lifts and moving floors](#part-iv-chapter-12-lifts-and-moving-floors)
  - [Chapter 13: Stairs](#part-iv-chapter-13-stairs)
  - [Chapter 14: Windows, switches and light](#part-iv-chapter-14-windows-switches-and-light)
  - [Chapter 15: Boom effects](#part-iv-chapter-15-boom-effects)
  - [Chapter 16: Teleporters, secrets, closets, voodoo dolls and exits](#part-iv-chapter-16-teleporters-secrets-closets-voodoo-dolls-and-exits)
- **Part V: Making maps**
  - [Chapter 17: Workflow](#part-v-chapter-17-workflow)
  - [Chapter 18: Designing a good map](#part-v-chapter-18-designing-a-good-map)

**Practice**

- **Part VI: SLADE**
  - [Chapter 19: What SLADE is](#part-vi-chapter-19-what-slade-is)
  - [Chapter 20: Graphics: patches, textures, flats and sprites](#part-vi-chapter-20-graphics-patches-textures-flats-and-sprites)
  - [Chapter 21: Text, sound and music lumps](#part-vi-chapter-21-text-sound-and-music-lumps)
- **Part VII: Ultimate Doom Builder**
  - [Chapter 22: What Ultimate Doom Builder is, and setting it up](#part-vii-chapter-22-what-ultimate-doom-builder-is-and-setting-it-up)
  - [Chapter 23: Drawing and editing in 2D](#part-vii-chapter-23-drawing-and-editing-in-2d)
  - [Chapter 24: Properties, actions and tags](#part-vii-chapter-24-properties-actions-and-tags)
  - [Chapter 25: Visual mode](#part-vii-chapter-25-visual-mode)
  - [Chapter 26: Checking, exploring and testing](#part-vii-chapter-26-checking-exploring-and-testing)
- **Part VIII: Recipes**
  - [Chapter 27: A first map from start to finish](#part-viii-chapter-27-a-first-map-from-start-to-finish)
  - [Chapter 28: Doors, keys and switches](#part-viii-chapter-28-doors-keys-and-switches)
  - [Chapter 29: Lifts, stairs, bridges and crushers](#part-viii-chapter-29-lifts-stairs-bridges-and-crushers)
  - [Chapter 30: Hurt floors, secrets, teleporters, traps and exits](#part-viii-chapter-30-hurt-floors-secrets-teleporters-traps-and-exits)
  - [Chapter 31: Boom features step by step](#part-viii-chapter-31-boom-features-step-by-step)
  - [Chapter 32: Custom textures, flats, skies and animations](#part-viii-chapter-32-custom-textures-flats-skies-and-animations)
  - [Chapter 33: Level info and music](#part-viii-chapter-33-level-info-and-music)
- **Part IX: Balancing and release**
  - [Chapter 34: Balancing ammo, health and armour](#part-ix-chapter-34-balancing-ammo-health-and-armour)
  - [Chapter 35: Packaging and release](#part-ix-chapter-35-packaging-and-release)
- [Appendix: quick reference](#appendix-quick-reference)
- [Further reading](#further-reading)

## Introduction {#introduction}

Every wall, room, door, lift and staircase in a Doom map comes down to five lists of records: points, lines, line sides, floor areas and objects. Once you know those five lists and how the engine reads them, every feature is a clever arrangement of them plus a number that says "do something when touched".

The book has two halves. The **theory** half (Parts I to V) explains how maps work, independent of any tool:

- **Part I, the WAD.** What a WAD file is, what a lump is, and which lumps make up a map and its resources.
- **Part II, map geometry.** Vertices, linedefs, sidedefs, sectors, things, and what the node builder adds.
- **Part III, the engine at play.** How movement, sight, sound and actions work, so you know what you are building against.
- **Part IV, building blocks.** One chapter per construction: doors, lifts, stairs, windows, switches, lights, Boom effects, teleporters, secrets and exits.
- **Part V, making maps.** The workflow from first sketch to release, and the design habits that make a map good to play.

The **practice** half (Parts VI to IX) shows how to do it with real tools:

- **Part VI, SLADE.** The WAD editor: lumps, graphics, textures, flats, sprites, text lumps, sound and music.
- **Part VII, Ultimate Doom Builder.** The map editor: setting it up, drawing in 2D, properties and actions, the 3D visual mode, checks and testing.
- **Part VIII, recipes.** Step by step: a first map, doors, keys, switches, lifts, stairs, bridges, crushers, hurt floors, secrets, teleporters, traps, exits, every common Boom effect, custom textures and skies, level names and music.
- **Part IX, balancing and release.** How much ammo, health and armour a map needs, and how to package and publish it.

The recipes refer back to the theory chapters for the "why"; read the theory once, then keep the recipes open while you build. An appendix collects the numbers you look up most.

### Map formats

The same ideas run through every format; they differ in which features the engine understands and how the records are stored.

| Format | Engines | What it adds |
| --- | --- | --- |
| Vanilla Doom (1993) | doom.exe, Chocolate Doom | The original binary format: about 140 linedef specials, 15 sector specials (numbered 1–17, with gaps), hard engine limits |
| Limit-removing | Crispy Doom, most modern ports | Vanilla features, but without the crashes from too many visible surfaces or too large a map |
| Boom (1998) | Boom, PrBoom+, dsda-doom, Woof!, GZDoom | Same binary records, plus "generalized" specials packed into the special number, scrollers, conveyors, friction, deep water, colormaps, translucency, sky transfer |
| MBF / MBF21 | PrBoom+, dsda-doom, Woof!, GZDoom | Boom plus extra thing flags, more monster behaviour options and DEHACKED extensions |
| Hexen format | ZDoom family | Specials with five arguments, scripting (ACS), polyobjects |
| UDMF | GZDoom, Eternity, dsda-doom | A text format with named fields: any property on any line, sector or thing, slopes, scripting |

This book teaches the classic binary format first, because every other format is built on its ideas. Boom features are covered where they matter; they are supported by almost every modern source port and are the usual target for new maps.

### Units and conventions

- **Map units.** The player is 56 units tall and 32 wide. If that is 1.8 m, one unit is about 3 cm horizontally. (Doom's pixels are stretched 1.2 times vertically, so heights look a little taller than widths.)
- **Typical sizes.** Doors 64 to 128 wide, corridors 128 to 256 wide, steps 8 to 24 high, rooms 128 to 256 tall.
- **Axes.** X grows east, Y grows north, Z (height) grows up. Angles are in degrees: 0 = east, 90 = north, 180 = west, 270 = south.
- **The grid.** Textures and flats come in sizes that are powers of two (64, 128, 256), so mappers work on a grid of 8, 16 or 32 units. Heights and widths in multiples of 8 make textures line up without fiddling.
- **Time.** The game runs at 35 tics per second. Speeds are given in units per tic, waits in tics or seconds.

### Tools

Most mappers draw in a map editor. **Ultimate Doom Builder** (UDB) is the standard; it runs on Windows and, through Mono, on Linux. **Eureka** is a lighter editor for Linux, macOS and Windows. **SLADE** edits WAD contents (lumps, textures, graphics, text). The editor runs a **node builder** (ZenNode, ZDBSP, ELFBSP, BSP) to produce the derived data of Chapter 8, and a **source port** such as dsda-doom, Woof! or GZDoom to test the map. Chapter 17 covers this workflow in general; Parts VI and VII cover SLADE and UDB in detail.

## Part I, Chapter 1: WAD files and lumps {#part-i-chapter-1-wad-files-and-lumps}

A WAD ("Where's All the Data") is a flat archive of named blobs called **lumps**. There are no folders and no compression: a header, the lump data, and a directory that lists each lump's name, position and size. Maps, wall textures, floor images, sprites, sounds, music, the colour palette and the menu graphics are all lumps.

### The file layout

| Part | Size | Contents |
| --- | --- | --- |
| Header | 12 bytes | 4-byte magic `IWAD` or `PWAD`, int32 number of lumps, int32 file offset of the directory |
| Lump data | any | The blobs, usually back to back (the format does not require any order or packing) |
| Directory | 16 bytes per lump | int32 offset, int32 size, 8-byte name padded with zero bytes |

All numbers are little-endian. Names are at most 8 characters, uppercase by convention (A–Z, 0–9 and a few symbols such as `[`, `]`, `-` and `_`). Two lumps may have the same name; what that means depends on who looks the name up.

### IWAD and PWAD

- An **IWAD** ("internal WAD") is a complete game: `DOOM.WAD`, `DOOM2.WAD`, `TNT.WAD`, `PLUTONIA.WAD`, or a free one such as Freedoom. The engine needs exactly one.
- A **PWAD** ("patch WAD") is an add-on loaded on top of an IWAD with `-file mymap.wad`. It holds only what it adds or replaces.

When the engine looks a lump up by name, it searches the directory from the end, and PWADs are added after the IWAD. So a PWAD's `MAP01`, `PLAYPAL` or `D_RUNNIN` (the MAP01 music) hides the IWAD's lump of the same name. That is how a PWAD replaces a level, a sound or a palette without touching the original game. Several PWADs can be loaded at once; the last one wins.

### Markers and namespaces

Some lumps are found not by name but by where they sit. A **marker** is a lump with size 0 whose only job is its name and position:

- A map is a marker (`MAP01`, or `E1M1` in Doom 1) followed by the map's data lumps in a fixed order (Chapter 2).
- Graphics of one kind sit between start and end markers: flats between `F_START` and `F_END`, sprites between `S_START` and `S_END`, patches between `P_START` and `P_END`. Boom-compatible ports also accept `FF_START`/`FF_END` and `SS_START`/`SS_END` in PWADs, and merge them with the IWAD's lists.

Everything between a pair of markers forms a **namespace**: a flat named `STEP1` and a patch named `STEP1` are different things. A lump placed outside its markers is invisible to the engine, which is the most common cause of a "texture/flat not found" error in a new PWAD.

## Part I, Chapter 2: The map lumps {#part-i-chapter-2-the-map-lumps}

A map is found by position, not by name. The marker lump `MAP01` (or `E1M1`) is followed by exactly these ten lumps, in this order. A missing or misplaced one makes the map fail to load.

| # | Lump | Record size | What it holds | Who makes it |
| --- | --- | --- | --- | --- |
| 0 | `MAP01` | 0 | The marker. Hexen-format and UDMF maps may put text here | You (the editor) |
| 1 | `THINGS` | 10 bytes | Player starts, monsters, items, decorations (Chapter 7) | You |
| 2 | `LINEDEFS` | 14 bytes | Lines between two vertices: walls, boundaries, triggers (Chapter 4) | You |
| 3 | `SIDEDEFS` | 30 bytes | The textured faces of the linedefs (Chapter 4) | You |
| 4 | `VERTEXES` | 4 bytes | Points (x, y) | You; the node builder adds more |
| 5 | `SEGS` | 12 bytes | Pieces of linedefs cut by the BSP | Node builder |
| 6 | `SSECTORS` | 4 bytes | Convex subsectors, each a run of segs | Node builder |
| 7 | `NODES` | 28 bytes | The BSP tree | Node builder |
| 8 | `SECTORS` | 26 bytes | Floor and ceiling areas (Chapter 6) | You |
| 9 | `REJECT` | 1 bit per sector pair | "Can sector A ever see sector B?" table | Node builder (or a reject builder) |
| 10 | `BLOCKMAP` | variable | 128 × 128 grid of lines, used for collision | Node builder |

Note the spelling `VERTEXES`: it is the original name and must be spelled that way.

The five lumps you author (`THINGS`, `LINEDEFS`, `SIDEDEFS`, `VERTEXES`, `SECTORS`) describe the map completely. The other five are **derived data** that make the map fast to draw and to collide with; Chapter 8 explains them. They must be rebuilt after every change to the geometry, which editors do when you save or test.

A few extra lumps can follow in other formats: Hexen-format maps add `BEHAVIOR` (compiled scripts) and sometimes `SCRIPTS` (their source). UDMF maps replace the whole list with a single `TEXTMAP` lump of text, followed by optional derived lumps such as `ZNODES`, and end with an `ENDMAP` marker.

### How the records point at each other

The lumps form a chain of indexes. A linedef stores the index of its two vertices and of its two sidedefs; a sidedef stores the index of the sector it faces; things store no references at all, only a position.

```
THINGS     (x, y)                       -> lies in whatever sector is at that point
LINEDEFS   v1, v2, front side, back side
             |          |          |
             v          v          v
VERTEXES   (x, y)    SIDEDEFS   textures, offsets, sector
                                              |
                                              v
                                    SECTORS  floor, ceiling, flats, light, special, tag
```

There is no list of rooms and no polygon per sector. A sector is whatever area is enclosed by the sidedefs that point at it. This is the single most important idea in Doom mapping, and Chapter 6 returns to it.

## Part I, Chapter 3: Resource lumps {#part-i-chapter-3-resource-lumps}

A map only names its textures, flats and thing types; the pictures and behaviour behind those names live in other lumps, usually in the IWAD. A mapper meets these most often.

### Colour: PLAYPAL and COLORMAP

- **`PLAYPAL`** holds 14 palettes of 256 RGB colours. Doom draws in 256 colours ("8-bit colour"): every pixel of every graphic is one byte, an index into the palette. The program itself is a 32-bit game for the 386; only its graphics use one byte per pixel. Palette 0 is normal; 1–8 are the red pain flashes, 9–12 the gold pickup flashes, 13 the green radiation-suit tint.
- **`COLORMAP`** holds 34 tables of 256 bytes. Each table maps a palette index to the index of a darker colour. Table 0 is full brightness and table 31 is nearly black; the sector's light level and the distance to the viewer pick a table for every wall column and floor span. Table 32 is the grey inverse used by invulnerability. This is how Doom does lighting without any colour arithmetic.

### Wall textures: patches, PNAMES, TEXTURE1/2

A wall texture is not an image of its own; it is a composition.

- **Patches** are images in the Doom picture format: a list of columns, each column a list of "posts" (runs of opaque pixels), so transparent gaps cost nothing. They sit between `P_START` and `P_END`.
- **`PNAMES`** is a numbered list of patch names.
- **`TEXTURE1`** (and `TEXTURE2` in Doom 1 and in many PWADs) define the textures: each has a name, a width, a height, and a list of patches placed at x/y offsets, referred to by their PNAMES index.

So `STARTAN3` is a 128 × 128 texture made from one or two patches. A PWAD that adds textures supplies its own patches, a PNAMES that still contains the IWAD's patches in the same order, and a TEXTURE lump with all textures it needs (the PWAD's `TEXTURE1` replaces the IWAD's completely). Texture heights should be powers of two up to 128 for vanilla; other widths and heights tile incorrectly in the vanilla renderer but work in modern ports.

### Floors and ceilings: flats

**Flats** are raw 64 × 64 images, exactly 4096 bytes of palette indexes, between `F_START` and `F_END`. They have no header and no transparency, and always tile on a fixed 64-unit world grid; you cannot shift or rotate them in the classic format. The flat name `F_SKY1` is special: a ceiling or floor with that flat shows the sky instead (Chapter 5).

### Sprites, sounds and music

- **Sprites** (between `S_START` and `S_END`) are the pictures of things: four-letter name, frame letter, rotation digit, such as `TROOA1` (imp, frame A, seen from the front). A map refers to things only by type number; the engine knows which sprite each type uses.
- **Sounds** are `DS*` lumps (digital) and `DP*` (PC speaker).
- **Music** is in `D_*` lumps, one per map (`D_RUNNIN` plays on MAP01), in the MUS format or, in modern ports, MIDI, OGG or MP3.

### Boom resource lumps

- **`ANIMATED`** defines animated textures and flats: a first and last name and a speed. The animation is every texture from the first to the last *in the order they are defined*, so that order must be kept. Without this lump the engine uses its built-in list (water, lava, slime, computer screens).
- **`SWITCHES`** lists pairs of switch textures (off and on). When a switch line is used, the engine swaps its texture with the partner.
- **`C_START` … `C_END`** hold extra colormaps, used for coloured underwater views and fog (Chapter 15).

### Lumps that change the game rather than the map

- **`DEHACKED`** is a text patch that changes thing properties, weapon behaviour, text strings and frame sequences. MBF21 extends it with new flags and actions.
- **`UMAPINFO`** (supported by most modern ports) gives each map a name, music, sky texture, next map and secret next map, intermission texts, the end-of-game screen, and **boss actions**: "when every monster of type X is dead, perform linedef special Y on tag Z". ZDoom-family ports read the richer `ZMAPINFO`/`MAPINFO` instead.

In the original games, several of these rules are hard-coded: MAP07 lowers tag 666 when all mancubi die and raises tag 667 when all arachnotrons die; leaving MAP15 by its secret exit leads to MAP31; MAP30's exit ends the game. UMAPINFO is the portable way to change such rules for your own maps.

## Part II, Chapter 4: Vertices, linedefs and sidedefs {#part-ii-chapter-4-vertices-linedefs-and-sidedefs}

The map is drawn top-down with straight lines. A **vertex** is a point, a **linedef** joins two vertices, and each linedef has one or two **sidedefs** that say what the wall looks like from that side and which sector lies on that side.

### Vertices

A vertex is two signed 16-bit integers, x and y. Coordinates run from −32768 to 32767, but distances over about 32000 cause overflow bugs in the original engine, so real maps stay well inside that. Linedefs refer to vertices by index, and two linedefs that meet at a corner share the same vertex. Two vertices at the same spot that are not merged leave a hairline gap: a broken map.

### Linedefs

| Field | Type | Meaning |
| --- | --- | --- |
| v1, v2 | int16 | Start and end vertex index |
| flags | int16 | Bit flags, below |
| special | int16 | Action number: 0 = plain line, otherwise a door, lift, switch, teleporter, scroller… (Chapter 10) |
| tag | int16 | Which sectors the action affects: all sectors with the same tag |
| front sidedef | int16 | Index into SIDEDEFS; always required |
| back sidedef | int16 | Index, or −1 (0xFFFF) for none |

**Direction defines the front.** Walk from v1 to v2: the front sidedef is on your right, the back sidedef on your left. Editors draw a small tick on the front side of each line.

```
                 back side (left)
   v1 o---------------------------------->o v2
                 front side (right)
```

**One-sided vs two-sided.** A linedef with only a front side is a solid wall with the void behind it; its front must face into the playable area, otherwise the player stands "outside" the map and the renderer breaks. A linedef with two sides separates two sectors; it can be walked and seen through unless its flags or the heights on both sides say otherwise.

### Linedef flags

| Bit | Value | Name | Effect |
| --- | --- | --- | --- |
| 0 | 1 | Impassable | Blocks players and monsters. Editors set it on one-sided lines by convention, although a one-sided line blocks anyway. Shots and sight still pass a two-sided impassable line |
| 1 | 2 | Block monsters | Monsters cannot cross; players can |
| 2 | 4 | Two-sided | Must be set exactly when a back sidedef exists; enables the see-through middle texture |
| 3 | 8 | Upper unpegged | Changes how the upper texture is aligned (Chapter 5) |
| 4 | 16 | Lower unpegged | Changes how the lower and middle textures are aligned |
| 5 | 32 | Secret | Drawn as a one-sided wall on the automap (hides secret doors); in Boom it also stops the line from showing as a door |
| 6 | 64 | Block sound | Sound passes through one such line but not two (Chapter 9) |
| 7 | 128 | Not on automap | Never drawn on the map |
| 8 | 256 | Already on automap | Drawn from the start |
| 9 | 512 | Pass use (Boom) | A use press goes through this line to a line behind it |
| 12 | 4096 | Block land monsters (MBF21) | Blocks walking monsters, lets flying ones pass |
| 13 | 8192 | Block players (MBF21) | Blocks players only |

### Sidedefs

| Field | Type | Meaning |
| --- | --- | --- |
| x offset | int16 | Shifts the textures horizontally, in pixels |
| y offset | int16 | Shifts them vertically |
| upper texture | 8 chars | Drawn where this side's ceiling is higher than the other side's |
| lower texture | 8 chars | Drawn where the other side's floor is higher than this side's |
| middle texture | 8 chars | The wall itself (one-sided), or a see-through overlay (two-sided) |
| sector | int16 | The sector this side faces |

The name `-` means "no texture". In the file the order is upper, lower, middle. One sidedef belongs to one line; the format allows several lines to share a sidedef record to save space ("compressed sidedefs"), but that breaks as soon as one of them needs its own offset or texture, so editors avoid it.

### The three texture slots at a glance

Picture yourself standing in sector A looking across a two-sided line into sector B. The front side faces you; it belongs to A.

- If B's ceiling is lower than A's, there is a strip of wall from B's ceiling up to A's ceiling: your side's **upper** texture.
- If B's floor is higher than A's, there is a strip from A's floor up to B's floor (a step, a ledge, a window sill): your side's **lower** texture.
- Between those strips is the opening. The **middle** texture, if set, is drawn across it like a sticker: bars, grates, fences.
- On a one-sided line only the middle texture matters: it fills the wall from floor to ceiling and repeats.

So a step needs a lower texture on the side facing the lower floor, and a lintel above a doorway needs an upper texture on the side facing the higher ceiling. The other side's upper and lower are only seen from the other sector. Chapter 5 covers how these strips are aligned and what goes wrong when one is missing.

## Part II, Chapter 5: Textures on walls {#part-ii-chapter-5-textures-on-walls}

Getting textures right is half the look of a map. This chapter covers what happens when a texture is missing, how textures are aligned, and the special cases: sky, see-through middles, animations and switches.

### Missing textures

If a wall strip exists (a step, a lintel) but the side has `-` in that slot, the renderer has nothing to draw. It leaves whatever was on screen before: the **hall-of-mirrors** smear, a classic sign of a missing lower or upper. Editors flag these as "missing texture" errors. The opposite case, a texture in a slot that has no strip, is harmless; it is just never seen. Some mappers set lower and upper on every two-sided line so a floor that moves later never exposes an empty slot.

### Alignment: offsets

Horizontally, a texture starts at the line's v1 and runs towards v2; the x offset shifts it. On a line that starts at x = 96 with a texture 128 wide, the pattern does not continue seamlessly from the line before it unless you shift it. Editors have **auto-align** commands that walk along connected lines and set each x offset to the running length, so brickwork continues around corners. The y offset shifts the texture vertically, for example to line a stripe up with a step.

### Alignment: pegging

Vertically, Doom "pegs" each texture to a reference height. The two unpegged flags change that reference.

| Texture | Default (pegged) | With the unpegged flag |
| --- | --- | --- |
| Upper | The texture's bottom sits on the lower ceiling and it grows upward | The texture's top sits on the higher ceiling (upper unpegged) |
| Lower | The texture's top sits on the higher floor | The texture is aligned as if it started at this side's ceiling (lower unpegged), so it lines up with the wall above it |
| Middle, one-sided | The texture's top sits on the ceiling | The texture's bottom sits on the floor (lower unpegged) |
| Middle, two-sided | Hangs from the lower of the two ceilings | Stands on the higher of the two floors (lower unpegged) |

The defaults are chosen for doors and lifts:

- A door is a sector whose ceiling moves up. Its face is the **upper** texture of the lines around it; pegged to the lower ceiling (the door's own), the door graphic rides up with the ceiling. The door's side walls (the **tracks**) are lower unpegged so their texture stays put while the ceiling moves.
- A lift's side walls are **lower** textures. Pegged to the higher floor, they move with the platform, which looks right for a platform with a pattern on its side; set lower unpegged when the pattern must stay fixed to the wall instead.

A useful habit: set lower unpegged on window sills and step faces that should continue the pattern of the wall around them, and upper unpegged on lintels for the same reason.

### The sky

A ceiling with the flat `F_SKY1` is drawn as sky: the sky texture (`SKY1`, `SKY2`, `SKY3` by map number in Doom II) is painted there, fixed to the view direction, not to the world. Two details matter:

- Between two sectors that both have a sky ceiling, the upper texture is **not drawn**, even if the ceilings differ. That lets an outdoor area have buildings of different heights whose tops all vanish into the same sky. It also means a lower sky ceiling next to a higher one creates an invisible wall of sky you can see "through": the classic trick for a tall building's roofline is to put the building's walls up to the same height as the surrounding sky.
- A non-sky ceiling next to a sky sector does show its upper texture, from its ceiling up to the sky height. A roofed porch or a door frame outdoors therefore shows a wall above it, all the way up; put such openings in walls that reach the sky.

The floor flat `F_SKY1` also works and shows the sky below (a bottomless pit look). Boom can give any sector a different sky through a transfer line (Chapter 15).

### See-through middle textures

On a two-sided line, a middle texture is drawn once across the opening, not repeated vertically, in Boom-family ports too (some UDMF ports have a per-line flag to tile it). Transparent pixels in its patches stay transparent, so grates (`MIDGRATE`), bars (`MIDBARS1`), fences and vines work. Rules:

- A middle texture does **not** block movement by itself. Make the line impassable if the player must not walk through the grate.
- It does not block shots or sight either: monsters see and shoot through bars, and so does the player.
- Never put a middle texture on the faces of a door or lift: it stays in the opening when the door opens and floats in the air.
- In vanilla, a middle texture on a two-sided line must be built from a single patch; a texture made of several patches draws as garbage there (the "Medusa effect"). Boom-family ports fix this.

Boom adds **translucency** with linedef special 260: the middle texture on that line is drawn 50% see-through, like glass or a force field (Chapter 15).

### Animated textures and switches

Animated textures and flats are ranges of names cycled by the engine: `NUKAGE1`–`NUKAGE3`, `FWATER1`–`FWATER4`, `SLADRIP1`–`SLADRIP3`. You apply the first one; the engine cycles through the rest. Animations are global: every surface with that texture changes at the same moment.

Switches are texture pairs: `SW1BRCOM` (off) and `SW2BRCOM` (on). When a player uses a line whose upper, lower or middle texture is a listed switch texture, the engine swaps it with its partner and plays the switch sound. A repeatable switch swaps back after one second. The texture only gives the visual; the action comes from the linedef's special (Chapter 10).

## Part II, Chapter 6: Sectors {#part-ii-chapter-6-sectors}

A **sector** is an area of floor with one floor height, one ceiling height, one light level and one pair of flats. Rooms, steps, door slabs, lift platforms, window sills, pools and the top of every crate are sectors. Doom has no rooms above rooms: at any (x, y) point there is exactly one floor and one ceiling.

### The record

| Field | Type | Meaning |
| --- | --- | --- |
| floor height | int16 | Z of the floor |
| ceiling height | int16 | Z of the ceiling |
| floor flat | 8 chars | Flat drawn on the floor |
| ceiling flat | 8 chars | Flat drawn on the ceiling; `F_SKY1` = open sky |
| light level | int16 | 0 (black) to 255 (full bright) |
| special | int16 | Damage, secret, blinking light, wind… (below) |
| tag | int16 | Lets linedef actions find this sector |

### A sector is defined by its sides

No polygon is stored for a sector. A sector is simply every sidedef that points at it; the engine (after the node builder) works out the area from that. So a sector can be several disconnected pieces, or have holes in it, as long as its sidedefs form closed loops. All pieces then share one floor, ceiling and light, and move together. The rules that must hold:

- **Every loop is closed.** Each vertex on a sector's boundary has a line coming in and a line going out.
- **Every sidedef on the boundary points to the right sector**, consistently on all lines.
- **Lines never cross.** Where two lines would cross, split both at a shared vertex.
- **No overlaps.** Two sectors cannot occupy the same area.

Broken sectors cause the classic glitches: floors that "bleed" into neighbouring areas, flats drawn in mid-air, monsters falling through the floor, the player getting stuck at an invisible seam. Editors build sectors for you when you draw closed shapes, and have a map-check that finds unclosed sectors and wrong sidedefs.

A common deliberate trick is the opposite: a **self-referencing sector**, a sector whose lines all have both sides pointing at it. The engine draws it as part of whatever surrounds it, which creates invisible platforms, "deep water" illusions and other effects in vanilla. They are fragile; Boom's transfer specials (Chapter 15) do the same jobs properly.

### Height differences make the architecture

Everything vertical in Doom comes from neighbouring sectors with different heights.

| What you see | How it is built |
| --- | --- |
| Step | A sector whose floor is 8 to 24 higher than its neighbour. Players and monsters climb at most 24 units at a time |
| Ledge or platform | A floor more than 24 above its neighbour: you can drop down but not climb up |
| Pillar or crate | A hole in the room's sector (void, its walls are one-sided), or a sector whose floor is raised to the ceiling or high enough that nobody climbs it |
| Doorway lintel | A small sector with a lower ceiling between two rooms |
| Closed door | A sector whose ceiling is down on its floor (Chapter 11) |
| Window | A sector in a wall with a raised floor and a lowered ceiling: you see through, you cannot walk through (Chapter 14) |
| Raised walkway | A long thin sector with a higher floor; its sides show lower textures |
| Pit or pool | A sector with a lower floor, often with an animated liquid flat |
| Outdoors | A ceiling with the flat `F_SKY1` (Chapter 5) |

Things need room: a gap between floor and ceiling under 56 stops the player, and each monster has its own height (Chapter 7). Monsters will not walk into a sector with too little room, and a ceiling that comes down on a thing either stops, or crushes it, depending on the action.

### Light

Light runs from 0 to 255, but the renderer only uses 16 steps (the value divided by 16), so values are set in steps of 16 (128, 144, 160 …). Light belongs to the sector, not to a surface: its floor, ceiling and walls share it. To light a spot under a lamp, make a small sector there with a higher light level. Distance darkens everything further away, which is why a dark room looks black beyond a few metres. Walls running exactly east–west are drawn one step darker, and north–south one step brighter ("fake contrast"), to make corners readable.

### Sector specials

The original specials, all available in every port:

| Special | Effect |
| --- | --- |
| 1 | Light blinks randomly |
| 2 / 3 | Light blinks every 0.5 s / 1 s |
| 4 | Blinks every 0.5 s and does 20 damage (strobe hurt) |
| 5 | 10 damage per hit (hellslime) |
| 7 | 5 damage per hit (nukage) |
| 8 | Light glows smoothly up and down |
| 9 | Secret: counted as found when the player stands in it |
| 10 | Ceiling closes 30 s after the level starts |
| 11 | 20 damage; ends the level when health falls below 11 (the end of Doom 1 episode 1) |
| 12 / 13 | Synchronized blink every 1 s / 0.5 s |
| 14 | Ceiling rises 5 minutes after the level starts |
| 16 | 20 damage (lava, super hellslime) |
| 17 | Flickering, fire-like light |

Damage hits once every 32 tics (about 1 s) while the player stands on the floor; the radiation suit blocks it, except that the 20-damage kinds can leak through now and then. Monsters are never hurt by damaging floors. (The Boom reference and some old editor configurations give 12 and 13 the other way round; the engine code has 12 = 1 s and 13 = 0.5 s.)

**Boom generalized sector specials** combine bits instead of picking one number: the low 5 bits hold only the light effect from the table above (1, 2, 3, 4, 8, 12, 13 or 17; type 4 keeps its 20 damage, but the old damage types 5, 7, 11 and 16 do nothing once a higher bit is set), and higher bits add damage (32 = 5, 64 = 10, 96 = 20), secret (128), friction (256, Chapter 15) and push/pull effects (512). So `96 + 128` = 224 is a secret floor that does 20 damage like lava, and `8 + 64` = 72 a glowing pool that does 10.

### The tag

A tag is just a number. A linedef with special 62 (lift) and tag 7 lowers every sector with tag 7. Many sectors can share a tag and move together; a sector can have only one tag. Some tag numbers are reserved by the game rules: 666 and 667 for the boss deaths of MAP07 and the Doom 1 episode ends. Keep tags unique per feature and you will never trigger the wrong thing.

## Part II, Chapter 7: Things {#part-ii-chapter-7-things}

A **thing** is anything that is not architecture: player starts, monsters, weapons, ammo, health, keys, lamps, corpses, barrels, teleport destinations. The record is five int16 values.

| Field | Meaning |
| --- | --- |
| x, y | Position. There is no z: a thing stands on the floor of the sector it is in. Flying monsters start on the floor too; things that hang from the ceiling are drawn from the ceiling down |
| angle | Facing in degrees, normally a multiple of 45: 0 east, 90 north, 180 west, 270 south |
| type | What it is, the "DoomEdNum" (tables below and in the appendix) |
| flags | Skill and mode bits |

### Flags

| Value | Meaning |
| --- | --- |
| 1 | Present on skills 1–2 (I'm too young to die, Hey not too rough) |
| 2 | Present on skill 3 (Hurt me plenty) |
| 4 | Present on skills 4–5 (Ultra-Violence, Nightmare) |
| 8 | Ambush ("deaf"): the monster ignores sounds and wakes only when it sees the player |
| 16 | Multiplayer only: absent in single-player |
| 32 (Boom) | Not in deathmatch |
| 64 (Boom) | Not in co-op |
| 128 (MBF) | Friendly: the monster fights on the player's side |

A thing with none of the skill bits 1, 2 and 4 never appears; that is the most common reason an item "vanished". **Difficulty is set entirely with these bits:** a base set of monsters on all skills, extra monsters only on 2 and 4, the toughest ones only on 4. The same goes for items: more health and ammo on the easy skills.

### Size, and why it matters

Every thing has a **radius** and a **height**. Doom's collision treats a thing as an axis-aligned square, 2 × radius on each side, not as a circle.

| Thing | Type | Radius | Height |
| --- | --- | --- | --- |
| Player | 1–4 | 16 | 56 |
| Zombieman / Shotgun guy / Chaingunner | 3004 / 9 / 65 | 20 | 56 |
| Imp | 3001 | 20 | 56 |
| Demon / Spectre | 3002 / 58 | 30 | 56 |
| Lost soul | 3006 | 16 | 56 |
| Cacodemon / Pain elemental | 3005 / 71 | 31 | 56 |
| Revenant / Arch-vile | 66 / 64 | 20 | 56 |
| Hell knight / Baron of Hell | 69 / 3003 | 24 | 64 |
| Mancubus | 67 | 48 | 64 |
| Arachnotron | 68 | 64 | 64 |
| Cyberdemon | 16 | 40 | 110 |
| Spider Mastermind | 7 | 128 | 100 |

The player needs a gap 32 wide and 56 high to pass. A spider mastermind needs a passage at least 256 wide.

### Common item types

| Type | Thing |
| --- | --- |
| 1 / 2 / 3 / 4 | Player 1–4 start |
| 11 | Deathmatch start |
| 14 | Teleport destination |
| 5 / 6 / 13 | Blue / yellow / red keycard |
| 40 / 39 / 38 | Blue / yellow / red skull key |
| 2005 / 2001 / 82 / 2002 | Chainsaw / Shotgun / Super shotgun / Chaingun |
| 2003 / 2004 / 2006 | Rocket launcher / Plasma gun / BFG9000 |
| 2007 / 2048 | Clip / Box of bullets |
| 2008 / 2049 | Shells / Box of shells |
| 2010 / 2046 | Rocket / Box of rockets |
| 2047 / 17 | Cell / Cell pack |
| 8 | Backpack |
| 2014 / 2011 / 2012 | Health bonus / Stimpack / Medikit |
| 2015 / 2018 / 2019 | Armor bonus / Green armor / Blue armor |
| 2013 / 83 | Soul sphere / Megasphere |
| 2022 / 2023 / 2024 | Invulnerability / Berserk / Partial invisibility |
| 2025 / 2026 / 2045 | Radiation suit / Computer map / Light amplification |
| 2035 | Exploding barrel |

Decorations (lamps, torches, trees, corpses, hanging bodies) have their own numbers; some are solid and block movement, others not. The appendix lists the most used ones.

### Placement rules

- **Not in walls.** The thing's square must fit fully inside open space. A monster whose square overlaps a wall is stuck and never moves (touching it is fine).
- **Not overlapping.** Two monsters whose squares overlap lock each other in place until one dies.
- **Room above.** Ceiling minus floor must be at least the thing's height, or it cannot move out of the spot.
- **Clear of moving parts.** Nothing on a door track or under a crusher unless that is the point; no solid decoration where it blocks a door or a narrow path.
- **Player starts in a quiet spot.** No monster should see the player on the first frame. Player 1's start is required; place 2–4 too if the map should work in co-op, and deathmatch starts for deathmatch.
- **Multiple player 1 starts** are allowed: the last one spawns the player, and every earlier one spawns a **voodoo doll**, a lifeless copy that takes damage for the player and can trigger lines (Chapter 16).
- Items are not solid: they may overlap each other and stand anywhere the player can reach, as long as they are inside a sector.

## Part II, Chapter 8: The node builder {#part-ii-chapter-8-the-node-builder}

The geometry you author is not what the engine draws. A 1993 PC could not sort hundreds of walls by distance 35 times a second, so Doom precomputes a **binary space partition** (BSP) of the map. A separate program, the **node builder**, takes your vertices, linedefs, sidedefs and sectors and writes `SEGS`, `SSECTORS`, `NODES`, `REJECT` and `BLOCKMAP`. Without them the map does not load. Common node builders are ZenNode, ZDBSP and ELFBSP (all shipped with Ultimate Doom Builder), ZokumBSP and the original BSP.

### BSP: splitting the map in two, again and again

1. Pick a **partition line**, usually along an existing linedef, extended infinitely in both directions.
2. Everything on its right goes into the front half, everything on its left into the back half. A linedef that crosses the partition is cut into two pieces at a new vertex.
3. Repeat for each half until every piece of space is **convex** and belongs to one sector.

The pieces of linedefs are **segs**. The convex leaf regions are **subsectors**. The tree of partition lines is the **nodes** lump. A good node builder picks partitions that split few lines and keep the tree balanced.

### Why it helps the renderer

From any viewpoint, the BSP tree tells you which side of each partition you are on. Walking the near side first and the far side second visits every subsector in front-to-back order with no sorting at all. The renderer draws the walls (segs) of each subsector, marks the screen columns that are now fully covered, and stops when the whole screen is covered. Bounding boxes stored in each node let it skip whole branches outside the view.

Floors and ceilings are filled in afterwards as **visplanes**: horizontal spans between the walls, one per distinct combination of height, flat and light. Sprites are drawn last, back to front, clipped against the walls in front of them.

### The derived lumps

| Lump | Record | What it holds |
| --- | --- | --- |
| `SEGS` | v1, v2, angle, linedef, side, offset | Each piece of a linedef. The offset says how far along the original linedef the piece starts, so textures continue correctly |
| `SSECTORS` | seg count, first seg | Each convex leaf: a run of consecutive segs |
| `NODES` | partition x, y, dx, dy; two bounding boxes; two children | The tree. A child with the high bit (0x8000) set is a subsector, otherwise another node |
| `REJECT` | one bit per sector pair | A set bit says "a monster in sector A can never see sector B", so the engine skips the expensive line-of-sight check. All zeros is always safe, just slower |
| `BLOCKMAP` | grid of 128 × 128 cells, each a list of linedefs | Collision and shots only test the lines in nearby cells instead of every line in the map |

### Limits

The original engine has hard limits that crash or glitch a map: more than 128 visplanes on screen, more than 256 drawn wall segments, too many sprites, a blockmap over 64 KB, more than 32767 segs or vertices. Limit-removing and Boom-family ports lift almost all of these, and node builders can write extended node formats (such as XNOD or DeePBSP) for very large maps. If you target vanilla or Chocolate Doom, test in a port that warns about these limits.

### Consequences for mapping

- **Rebuild nodes after every change.** Editors do it when you save or test.
- **Walls can never move sideways.** The BSP is fixed, so floors and ceilings can change height at run time, but the lines stay where they are. Every "moving" thing in Doom (doors, lifts, crushers, stairs, bridges) is a floor or ceiling going up or down. Sideways-moving walls (**polyobjects**) exist only in Hexen-format and UDMF ports.
- **REJECT can be used as a trick.** A hand-edited reject table can stop monsters in one area from ever seeing another. It is rarely needed and easy to break; leave it to the node builder.
- **Odd rendering bugs** (walls missing at some angles, a "slime trail" of the wrong flat along a line) are usually node-builder rounding issues on very long or diagonal lines; splitting the line or using another node builder fixes them.

## Part III, Chapter 9: The engine at play {#part-iii-chapter-9-the-engine-at-play}

With geometry, things and nodes in place, the engine runs the game at 35 tics per second. This chapter covers the rules a mapper builds against: how things move, see, shoot and hear.

### Movement

- **Step height 24.** A player or monster can move onto a floor at most 24 units higher than the one it stands on. Anything taller is a wall, but you can always drop down.
- **Headroom.** The space it moves into must have ceiling minus floor at least the thing's height, and the ceiling there must be above its head.
- **Falling never hurts.** Players fall with a fixed gravity and take no damage, however far.
- **Momentum.** A running player keeps moving forward while falling, so a running jump off a ledge carries roughly 100 to 150 units across a gap. Players also slide along walls. Both are why a gap that "cannot be crossed" sometimes can; test it.
- **Monsters** are stopped by impassable and block-monsters lines, never step down a drop higher than 24 on their own (they do not jump off ledges), and will not enter a gap too small for them. Flying monsters (cacodemon, lost soul, pain elemental) ignore floors and steps but not walls.
- **Things are blocked by things.** Solid decorations, monsters and the player block each other; items and corpses do not.
- **Running into the void is impossible**: one-sided lines always block.

### Using things

The player "uses" (opens, presses) a line by facing it within 64 units and pressing the use key. The use check passes through open two-sided lines that have no special; it stops at the first line that has a special (unless that line has the Boom pass-use flag) or at a wall that closes the way. Only the front side of a line can be used. Monsters can open some doors by walking into them (Chapter 11) but never press switches.

### Sight and shooting

- **Hitscan** weapons (pistol, shotgun, chaingun, zombie shots) trace a line through the blockmap and stop at the first one-sided wall, solid thing, or two-sided line where the opening at that height is closed. Openings are judged in 3D: a shot passes over a low sill and under a lintel when the gap at that point is high enough. Middle textures (bars, grates) do not stop shots.
- **Projectiles** (rockets, plasma, imp fireballs) are moving things and collide like other things.
- **Line of sight** follows the same rules. A monster sees the player only in front of it (a 180° field of view), unless it is already awake, or the player is right next to it.
- **Auto-aim**: vertical aim is automatic in the original game; it picks targets above or below within a narrow cone.

### Sound and waking monsters

Monsters start asleep. They wake when they **see** the player, or when they **hear** a noise:

- When the player fires a weapon (any weapon, even the fist), the noise floods out from the player's sector through every connected sector: across two-sided lines whose opening is not closed. A closed door stops it.
- Lines with the **block sound** flag let the sound pass one such line, but not a second. Two block-sound lines in a row isolate an area.
- Every monster in a sector the sound reached wakes up and starts hunting, unless it has the **ambush** flag: then it waits until it actually sees the player.

This is the mapper's main tool for pacing: whole rooms of monsters stay where they were put until the player comes near, opens a door or fires a shot nearby. Monster closets (Chapter 16) depend on it.

### How monsters chase

An awake monster walks towards its target in one of eight directions, re-deciding every few steps, and attacks when it can see the target. It is not a pathfinder: it cannot plan a route around a long wall and gets stuck behind obstacles, on the wrong side of a fence or on ledges it cannot step down. When a monster is hit by another monster, it may turn to fight it ("infighting"), which the player can use. Teleport lines and lifts work for monsters too when the special allows it (Chapter 10).

## Part III, Chapter 10: Actions: specials, triggers and tags {#part-iii-chapter-10-actions-specials-triggers-and-tags}

All interactivity in the classic format runs through one mechanism: a linedef's **special** number, which also fixes its **trigger type**, and its **tag**.

1. The player (or a monster, for some specials) triggers the linedef.
2. The engine looks up the special: what to do (open a door, lower a floor, start a lift), how fast, how far, and whether it can happen again.
3. It finds every sector whose tag equals the linedef's tag and starts a moving "thinker" on each.

The exception is **manual** ("door") specials such as 1, 26–28, 31–34, 117 and 118: they have tag 0 and act on the sector on the line's **back** side, the sector behind the line you pressed. That is why a door's faces must point their back side into the door.

### Trigger types

| Code | Trigger | How it fires | Typical use |
| --- | --- | --- | --- |
| W1 | Walk, once | The player crosses the line | Traps, closets opening as you enter a room |
| WR | Walk, repeatable | Every crossing | Teleporters, lifts that call themselves |
| S1 | Switch, once | Use on the line | A lever that raises a bridge |
| SR | Switch, repeatable | Every use | Lift buttons, light switches |
| G1 / GR | Gun | A hitscan shot hits the line | Shoot-the-target puzzles |
| D1 / DR | Door (manual) | Use on the line; acts on the back sector | Plain doors, key doors |

- **Walk lines** fire when the centre of the player crosses the line, in either direction (a few specials only from the front). They must be two-sided lines you can walk through: often an invisible line across a corridor or along a step edge. A thing standing on the line has not crossed it.
- **Switch lines** can be one-sided. If the line's texture is a switch texture (Chapter 5) it flips; the action happens either way.
- **Monsters** can trigger only a few walk specials: 4 (door open-wait-close), 10 and 88 (lifts) and the teleporters 39, 97, 125 and 126. By bumping into them they open plain manual doors (special 1), but never key doors or lines with the secret flag. They cannot use switches.
- **Gun lines** are triggered by hitscan only, not by projectiles.

### Moving sectors and their targets

Each action creates a thinker that moves a floor or a ceiling a few units per tic until it reaches its target. Targets are almost always **relative to the neighbouring sectors** (sectors that share a line with the moving one):

| Target | Meaning |
| --- | --- |
| Lowest neighbour floor (LnF) | Lowers to the lowest floor of any neighbour |
| Highest neighbour floor (HnF) | Moves to the highest neighbouring floor |
| Next higher / next lower floor | The nearest neighbour floor above / below the current one |
| Lowest neighbour ceiling (LnC) | Floors rise to it, ceilings lower to it |
| Highest neighbour ceiling (HnC) | Ceilings rise to it |
| Floor + 24, + 32 (Boom), + 512, or by the height of the shortest lower texture | Fixed or texture-based distances |
| Lowest neighbour ceiling − 4 | Where a door opens to |

That is why so many constructions depend on which sectors touch which: a lift lowers to the lowest floor among its neighbours, so a small dummy sector next to it, at the right height, decides where it stops. If a sector has no neighbour at the wanted height, the move does nothing, or goes somewhere unexpected.

Speeds are in units per tic: slow 1, normal 2, fast 4, turbo 8 (doors open at 2, "blazing" doors at 8; lifts move at 4). In vanilla, a sector can run only one mover at a time, floor or ceiling: a second action on a sector that is still moving is ignored until the first finishes. Boom allows one floor mover and one ceiling mover at once.

Some actions also copy a texture and special: "lower floor and change texture" (37) copies the floor flat and special from the neighbour it moved to, which turns a floor into lava as it sinks, or removes the damage from a drained pool.

### Boom generalized specials

Vanilla specials are a fixed list of about 140 combinations. Boom adds **generalized** specials: whole families of behaviour packed into the bits of the special number itself.

| Range | Category |
| --- | --- |
| 0x6000–0x7FFF | Floors |
| 0x4000–0x5FFF | Ceilings |
| 0x3C00–0x3FFF | Doors |
| 0x3800–0x3BFF | Locked doors |
| 0x3400–0x37FF | Lifts |
| 0x3000–0x33FF | Stairs |
| 0x2F80–0x2FFF | Crushers |

The low 3 bits are always the trigger: 0 W1, 1 WR, 2 S1, 3 SR, 4 G1, 5 GR, 6 D1, 7 DR. The next bits pick the speed, the target, the direction, whether monsters may use it, whether textures and specials are copied, and whether it crushes. A generalized floor, for example:

| Bits | Field | Values |
| --- | --- | --- |
| 0–2 | Trigger | W1 … DR, as above |
| 3–4 | Speed | slow, normal, fast, turbo |
| 5 | Model / monsters | With change: which sector is the texture model; without: monsters may trigger |
| 6 | Direction | down / up |
| 7–9 | Target | highest neighbour floor, lowest neighbour floor, next neighbour floor, lowest neighbour ceiling, ceiling, shortest lower texture, 24 units, 32 units |
| 10–11 | Change | none, copy texture and zero the special, copy texture only, copy texture and special |
| 12 | Crush | yes / no |

Editors such as Ultimate Doom Builder have a dialog that builds the number from these choices; nobody adds the bits by hand. Generalized doors add delay and lock choices, generalized stairs a step size and direction (Chapter 13), and generalized crushers a speed and a silent option.

## Part IV, Chapter 11: Doors {#part-iv-chapter-11-doors}

A Doom door is a thin sector whose ceiling rests on its floor. Opening it raises the ceiling to **4 units below the lowest neighbouring ceiling**; closing lowers it back to the floor. Nothing moves sideways, so every door slides up.

### Anatomy

Top-down, a door in a wall between two rooms:

```
   room A        frame   door   frame        room B
            |  a     |  slab  |    b  |
  ----------+--------+--------+-------+----------
            |        |        |       |
            |        |        |       |
  ----------+--------+--------+-------+----------
                     ^ door faces ^
```

- **The slab** is a sector usually 8 to 16 deep and 64 or 128 wide. Floor = the floor of the rooms, ceiling = floor (closed).
- **The faces** are the two lines between the slab and its neighbours. They carry the special (for example 1) and must have their back side on the slab, so draw them pointing the right way or flip them. Their **upper texture** is the door graphic (`BIGDOOR2`, `DOOR3` …); pegged to the lower ceiling by default, it rides up with the slab.
- **The tracks** are the slab's two short side walls. They show `DOORTRAK` or similar and are set **lower unpegged** so the texture stays put while the ceiling moves.
- **The frames** (optional) are short sectors on each side whose ceiling is the door's open height, for example 112 or 128. They give the opening a lintel and stop the door from opening all the way into a tall room's ceiling: the slab opens to the lowest neighbouring ceiling minus 4. Without frames, a door in a 256-tall room opens to 252.
- **The lintel** above the opening is the upper texture of the room-to-frame line, seen from the room. Each room can show its own wall texture there.
- **No middle texture** on door faces: it would hang in the opening when the door is up.

A door 128 wide and 112 tall with frames 8 deep each and a 16-deep slab is a common size; `BIGDOOR` textures are 128 wide, `DOOR1`/`DOOR3` are 64.

### Door specials

| Special | Trigger | Behaviour |
| --- | --- | --- |
| 1 | DR | Open, wait 4 s, close. The standard door; monsters can open it |
| 31 | D1 | Open and stay open |
| 117 / 118 | DR / D1 | Blazing (fast) versions of 1 and 31 |
| 26 / 27 / 28 | DR | Blue / yellow / red key: open, wait, close |
| 32 / 34 / 33 | D1 | Blue / yellow / red key: open and stay |
| 2 / 3 / 4 | W1 (tagged) | Open and stay / close / open-wait-close |
| 16 | W1 (tagged) | Close, wait 30 s, open again |
| 103 | S1 (tagged) | Open and stay: a switch somewhere opens a door elsewhere |
| 46 | GR (tagged) | Open and stay when shot |
| 133 / 137 / 135 (S1), 99 / 136 / 134 (SR) | S1 / SR | Blue / yellow / red key switch: opens a tagged door fast and it stays open |

Manual specials (the D types) take tag 0 and act on the sector behind the line. Tagged specials (W, S, G) open every sector with the tag; a tagged door sector can also have manual faces, so the player can open it by hand later.

### Key doors

A key door is a manual door whose special demands a key. Two conventions help the player:

- **Mark it in the key's colour**: coloured door textures or coloured strips on the frame (`DOORBLU`, `DOORYEL`, `DOORRED` in the IWADs). Boom-family ports draw key doors in their colour on the automap (the original game does not).
- **Use the colours for key doors only**, so the player never mistakes a plain door for a locked one.

A keycard and a skull key of the same colour open the same doors. Boom generalized locked doors (0x3800–0x3BFF) can also demand a specific kind, any key, or all three.

### Remote, secret and one-way doors

- **Remote door:** a door sector with a tag, opened by a switch (103) or a walk line (2) somewhere else. Leave the faces without a special, or give them 1 as well.
- **Secret door:** give the face the wall's own texture instead of a door graphic, set the **secret** flag so the automap shows a solid wall, and usually D1 31 so it stays open. Players find it by pressing walls; a small visual hint (a misaligned texture, a different light) is good manners.
- **One-way door:** put the special only on the face towards the side it should open from. The other face is a plain line, and the door cannot be opened from there. Make sure the player can never be trapped on that side.
- **Monster closet door:** a door the player never touches, opened by a walk line the player crosses (Chapter 16).

### Boom generalized doors

Generalized doors (0x3C00–0x3FFF) let you choose speed (slow to turbo), kind (open-wait-close, open-stay, close-stay, close-wait-open), the wait time (1, 4, 9 or 30 s) and whether monsters can open them, with any of the eight trigger types. A shootable door that opens fast and closes after 9 seconds is one number away.

## Part IV, Chapter 12: Lifts and moving floors {#part-iv-chapter-12-lifts-and-moving-floors}

Everything in this chapter is a sector whose floor (or ceiling) moves when a tagged line is triggered. What differs is where it goes, whether it comes back, and whether it repeats.

### The classic lift

A lift is a platform sector at the height of the upper level. Triggered, it lowers to the **lowest neighbouring floor**, waits 3 seconds, and rises back to where it started.

```
   upper floor 128     lift 128         lower floor 0
  ------------------+---------------+--------------------
                    |  tag 5        |
                    |  (sector)     |
  ------------------+---------------+--------------------
                    ^ WR 88 lines all round, or SR 62 switches
```

- Give the platform the tag, and put the trigger on the lines around it: **WR 88** (walk-over, monsters can use it) on the platform's edges, so walking onto it from below calls it down, or **SR 62** (switch) on a wall next to it, or both: a switch at the bottom and walk lines at the top.
- The platform's side faces, seen from below, are **lower textures** of its boundary lines. Use a texture with a strong pattern (`PLAT1`, `SUPPORT2`) so the player recognises it as a lift.
- Mark the floor too: a lift flat such as `STEP2` or a strip of light.
- Because it lowers to the lowest neighbour, every sector that touches the platform counts. A deep pit next to the lift would make it sink into the pit; put a short border sector between them if needed.

### Floors that move once

| Special | Trigger | Effect | Use |
| --- | --- | --- | --- |
| 23 / 38 | S1 / W1 | Lower floor to lowest neighbour floor | Drop a pillar to reveal something, sink a stage |
| 19 / 102 | W1 / S1 | Lower floor to highest neighbour floor | Lower a block level with the room around it |
| 18 / 119 | S1 / W1 | Raise floor to next higher neighbour floor | Raise a step or a bridge segment up to its neighbours |
| 5 / 101 | W1 / S1 | Raise floor to lowest neighbour ceiling | Raise a floor until it closes the room off |
| 37 | W1 | Lower to lowest neighbour and copy its flat and special | A floor that sinks into lava and becomes lava |
| 58 / 59 | W1 | Raise floor by 24 / by 24 and change texture | Small fixed steps |
| 30 / 96 | W1 / WR | Raise floor by the height of the shortest lower texture | Precise rises set with textures |
| 140 | S1 | Raise floor by 512 | Very tall rises |

**A rising bridge** over a pit or lava: build the bridge as a row of sectors whose floor starts low (in the liquid), plus a sector at the right height on each end. A switch with "raise floor to next higher floor" (18 or 119) raises every segment to the floor of its next higher neighbour, which is the bank, so the bridge comes up level with it. If a segment's only neighbours are other segments and the liquid, "next higher" finds nothing and that segment stays down; make sure each segment touches a sector at the target height, or use "raise floor by 24" style specials with a known distance.

**A sinking floor** (38, 23) is a classic trap: the floor drops away under the player into a room full of monsters, or into a pit with a way back out.

### Perpetual platforms

**53** (W1) / **87** (WR) start a platform that moves between its lowest and highest neighbouring floor forever, waiting 3 s at each end. **54** / **89** stop it. Use them for moving stepping stones over lava, a platform that runs past a ledge, or an obstacle in an arena.

### Boom elevators

An elevator moves floor **and** ceiling together, so it is a closed car rather than an open platform. Boom has three families, each in W1, WR, S1 and SR versions: up to the next higher floor (227–230), down to the next lower floor (231–234), and to the floor of the sector the triggering line is in (235–238). So a car with **230** (SR, up) and **234** (SR, down) switches inside, plus **238** (SR) call buttons on the landings, makes a working elevator. The floors of the car's neighbours define the stops, as with lifts.

### Crushers

A crusher is a ceiling that moves down to 8 units above the floor and back up, over and over, hurting anything underneath.

| Special | Trigger | Effect |
| --- | --- | --- |
| 6 / 77 | W1 / WR | Fast crusher; keeps its speed when it hits something |
| 25 / 73 | W1 / WR | Slow crusher, slows down when it hits something |
| 141 | W1 | Silent crusher |
| 49 | S1 | Start a slow crusher by switch |
| 57 / 74 | W1 / WR | Stop a crusher |

The crusher sector needs its normal ceiling where you want the top of the stroke. Things caught under it take 10 damage every few tics. Boom generalized crushers (0x2F80–0x2FFF) and generalized ceilings with the crush bit give any speed and an optional silent mode. A row of crushers with different resting heights runs out of step and looks more mechanical.

### Ceilings that move

The ceiling versions of the floor specials exist as well: **41** (S1) lowers a ceiling to the floor (a trap that closes a passage), **40** (W1) raises a ceiling to the highest neighbour ceiling, **44** (W1) lowers it to 8 above the floor. Raising a ceiling reveals what was hidden above, such as a cage or a closet that opens from the top.

## Part IV, Chapter 13: Stairs {#part-iv-chapter-13-stairs}

### Static stairs

A staircase is a row of sectors, each 8 to 24 units higher than the one before. Typical steps are 16 high and 24 to 64 deep. Each step's front face is the **lower texture** of the line between it and the step below, seen from below: use a step texture (`STEP1`–`STEP6`) or the wall texture with lower unpegged so the pattern continues. Give the steps a slightly different light, or a strip of `STEP` flat on each edge, so the player can read them.

Curved and spiral stairs are the same idea with wedge-shaped sectors; editors have a stair-drawing tool that makes them from a path. Keep every step at least 32 wide (the player's width) and avoid steps over 24, which the player cannot climb.

### Stairs that build themselves

A **stair builder** special raises a whole staircase out of a flat floor when triggered.

| Special | Trigger | Step | Speed |
| --- | --- | --- | --- |
| 8 / 7 | W1 / S1 | 8 | slow |
| 100 / 127 | W1 / S1 | 16 | turbo |
| 256 / 257 (Boom) | WR | 8 / 16 | slow / turbo |
| 258 / 259 (Boom) | SR | 8 / 16 | slow / turbo |

How the builder finds the steps:

1. It starts with every sector that has the line's **tag** and raises it by one step.
2. From that sector, it looks at the lines whose **front side** faces this sector and whose back sector has the **same floor flat**. That back sector becomes the next step, raised by two steps; then the same search from there, and so on.
3. It stops when no such neighbour exists.

So the steps of a builder staircase are drawn at floor level, all with the same floor flat, connected by lines that point the right way (their front side on the lower step, the back side on the next one). The surroundings must use a **different** floor flat, otherwise the builder wanders into the room. Only the first step carries the tag.

```
  tag 9                          front sides face the lower step
 +------+------+------+------+
 | 1st  | 2nd  | 3rd  | 4th  |   all steps floor 0, flat FLAT20
 +------+------+------+------+   room around them: another flat
        <------ line direction: each line points so its right side is the lower step
```

A builder can raise stairs out of a pool to a bridge, or out of the floor of a pit to make it climbable after a switch. Since the steps are flush with the floor before, put the walls that become step faces (lower textures) on them in advance; they show as soon as the steps rise.

### Boom generalized stairs

Generalized stairs (0x3000–0x33FF) choose the trigger, speed (slow to turbo), step size (4, 8, 16 or 24), **direction** (up or down) and whether to ignore the floor-flat rule. Going **down** gives a lowering staircase: a flat floor that sinks away under the player into a flight of steps, each lower than the one before. Since a step down can be any size, the bottom can end far below the start. As with any one-way drop, make sure there is a way back up or that the player does not need to return.

## Part IV, Chapter 14: Windows, switches and light {#part-iv-chapter-14-windows-switches-and-light}

### Windows

A window is a sector in the thickness of a wall, with its floor raised to sill height and its ceiling lowered to the top of the opening. You see through it; you cannot climb through it if the sill is more than 24 above the floor on both sides.

```
   room A          window          room B
             | sill 48, top 112 |
  -----------+------------------+-----------
```

- The wall below the opening is the **lower** texture of each side's line into the window; above it, the **upper** texture. Set lower unpegged and upper unpegged so the wall pattern runs continuously around the opening.
- The window sector's own floor and ceiling show as the sill and the head of the opening; a metal or stone flat reads well.
- For **glass**, add a middle texture on one of the two lines and make both impassable. Boom special 260 on that line makes the middle texture translucent. Remember that shots pass through: Doom has no glass that stops bullets.
- For **bars**, use a middle texture such as `MIDBARS3` and the impassable flag. Monsters behind bars see and shoot the player.
- A window whose sill is 24 or less is a doorway: the player can climb through. Use at least 32, or the impassable flag.

### Switches

A switch is a line with a switch texture and a switch special (S1, SR). Two practical rules:

- **Put it where the player expects to press it.** A switch on a big wall is easy to miss; a switch in a small **recess** (a sector 8–16 deep and as wide as the switch texture, usually 64, with a lower ceiling and maybe a light) reads as "press me". Switch textures are usually 64 × 128 with the button in the lower half, so a recess 128 tall shows the whole graphic.
- **Show what it did.** A switch that opens something far away should be followed by something the player sees or hears: a door that opens in view, a lift that comes down, a light that changes. Otherwise, place it so the change is visible from the switch.

The texture shown is whichever slot is visible: on a one-sided wall, the middle texture; in a recess or on a step face, the upper or lower texture, aligned with offsets so the button sits right.

### Light effects

Light is per sector, so lighting is drawn with sectors:

- **Light pools.** A small sector under a lamp, brighter than the room, with smaller sectors around it to make a gradient. Light textures (`LITE3`, `TLITE6_4`) and bright flats on the ceiling sell the source.
- **Shadows.** Darker sectors where a beam, pillar or doorway would cast a shadow.
- **Blinking and flickering** with the sector specials 1, 2, 3, 8, 12, 13 and 17 (Chapter 6). Synchronised blinks (12, 13) look like machinery; 17 looks like fire.
- **Lights changed by actions:** 35 (W1) turns the tagged sectors' light to 35, 12 (W1) to the brightest neighbour, 13 (W1) to 255, 104 (W1) to the darkest neighbour, 17 (W1) starts blinking. Switch versions exist (139, 138 …). A room that goes dark when the player grabs the key is a classic trap.
- **Light transfer (Boom):** 213 sets the floor of tagged sectors to the light of the line's own sector; 261 does the same for the ceiling. This lights a floor and its ceiling differently, for example a glowing pool under a dark ceiling.

Keep important things readable: the player should see the edge of a pit, a key and the way on. Darkness is for atmosphere and ambush, not for hiding the path.

## Part IV, Chapter 15: Boom effects {#part-iv-chapter-15-boom-effects}

Boom added a set of **transfer** and **effect** specials that work differently from doors and lifts: they are not triggered by the player. They act from the moment the level starts, on the sectors with the line's tag, and most of them read a property from the line itself (its length and direction, its texture names) or from the line's own sector. The line is usually placed in a small, sealed **control sector** outside the playable map, where the player never sees it.

### Scrollers and conveyors

| Special | Effect |
| --- | --- |
| 48 | Scroll this line's wall texture to the left (vanilla) |
| 85 | Scroll this line's wall texture to the right |
| 250 / 251 | Scroll the ceiling / floor flat of the tagged sectors |
| 252 | Carry things on the floor of the tagged sectors (no visual scroll) |
| 253 | Scroll the floor **and** carry things: a conveyor |
| 254 | Scroll the wall textures of the lines with the same tag: the control line's component along the wall sets the horizontal speed, its component across the wall the vertical speed |
| 255 | Scroll this line's texture by its sidedef's x and y offsets each tic |

For 250–254 the **direction and length of the control line** set the direction and speed: the longer the line, the faster the scroll (a line 32 units long moves about 1 unit per tic). Variants 214–218 and 245–249 take their speed from how fast another sector's floor or ceiling moves, which ties a scroll to a lift.

Uses: conveyor belts, rivers and lava with a current, waterfalls (scrolling a wall texture downward with 255 and a y offset), a moving walkway in a funhouse. A player can walk against a slow conveyor; a fast one pushes the player back. Monsters and items ride conveyors too.

### Friction: ice and mud

Special **223** sets friction for the tagged sectors from the length of the line: a line longer than 100 makes the floor slippery (ice), shorter than 100 makes it sticky (mud). Friction only applies where the sector's special has the friction bit (256, Chapter 6) set. The player keeps sliding on ice and needs a run-up to cross mud.

### Wind, current and point push

- **224** (wind) pushes everything in the tagged sectors along the line's direction, with a strength set by its length; **225** (current) does the same only for things touching the floor, such as players wading through water.
- **226** (point push/pull) acts around a special thing, type 5001 (push) or 5002 (pull), placed in the tagged sector: a whirlpool that pulls the player in, or a vent that pushes away.
- All three need the push/pull bit (512) in the sector special.

### Deep water

Special **242** gives the tagged sectors a second, "fake" floor and ceiling: the floor and ceiling of the **line's own sector** (the control sector). The real floor stays where it is. The player sees a water surface at the fake height (drawn with the tagged sector's own floor flat; the control sector's flats are what you see from underneath), can walk on the real floor below it, and sees an underwater view when the camera is below the surface. The line's upper, lower and middle textures can name **colormaps** (from `C_START`…`C_END`): the upper texture for a view from above the fake ceiling, the middle texture for a view between fake floor and fake ceiling, the lower texture for a view from below the fake floor (underwater). That is how the underwater view is tinted blue, green or red. Deep water is decoration and view only: the player does not swim; they walk on the real floor.

### Sky transfer

**271** puts the line's **upper texture** as the sky on every tagged sector with a sky ceiling, instead of the map's default sky; **272** does the same, mirrored. With two or three transfer lines and tags, one map can have a sunset over one area and stars over another. Every sky sector that should show the new sky must carry the tag.

### Translucency

**260** draws the middle texture of this line (or, with a tag, of every line with that tag) at 50% translucency. Glass, force fields, ghostly curtains. The `TRANMAP` lump can define other blending tables.

### Other transfers

- **213 / 261** transfer light to the floor / ceiling of tagged sectors (Chapter 14).
- **242** can tint a whole area through its colormaps without any water: set the control sector's floor below the real floor and name a colormap in the middle texture slot.
- Give every effect line a real, unique tag. Tag 0 is not "all sectors"; most of these specials then do nothing, and some act on unexpected sectors.

## Part IV, Chapter 16: Teleporters, secrets, closets, voodoo dolls and exits {#part-iv-chapter-16-teleporters-secrets-closets-voodoo-dolls-and-exits}

### Teleporters

A teleporter is a walk line with special **97** (WR) or **39** (W1) and a tag. Crossing it from the **front side** moves the thing to the **teleport destination** (thing type 14) that stands in a sector with that tag, facing the destination's angle.

- The usual pad is a small sector with a teleport flat (`GATE1`–`GATE4`) whose boundary lines all carry 97 and point outward (front side outside), so stepping onto the pad from any side teleports.
- The destination sector gets the tag; the destination thing sits in it. Leave room: anything standing on the destination when a player arrives is **telefragged** (killed). Monsters cannot telefrag (except on MAP30 in the original game): a monster whose destination is occupied simply stays where it is.
- Monsters use 39 and 97 too. **125** / **126** are monster-only teleporters (W1 / WR): use them to bring monsters into an arena from a hidden pen while the player cannot follow.
- Boom adds **silent** teleporters without flash or sound: **207**/**208** (W1/WR) and 209/210 (S1/SR) send the thing to a destination and keep its angle relative to it, and **243**/**244** (W1/WR, line-to-line) move the thing to the same relative spot on another line with the same tag; 262/263 are reversed versions, and 264–269 are monster-only versions of these teleporters. Line-to-line teleports make seamless illusions, such as a corridor that loops forever.

### Secrets

A secret is a sector with special **9** (or the Boom secret bit, 128). It counts when the player stands in it; the end-of-level screen shows the percentage found. Good secrets:

- reward attention: a misaligned texture, an odd light, a gap in a pattern, a ledge seen from below;
- are reachable once found, usually behind a secret door (Chapter 11) or by a jump, a lift or a switch;
- hold something worth having: armour, a power-up, a better weapon early, ammo.

The secret sector must be one the player actually walks into, not a decorative area behind glass, or the secret can never be counted.

### Monster closets and ambushes

A **monster closet** is a small hidden room full of monsters behind a door the player never touches. A walk line elsewhere (W1 2 open door, or 103 by switch) opens it:

- Put the trigger where the player commits: crossing into a room, picking up a key (W1 lines all round the key's pedestal), stepping off a lift.
- Give the closet a door, or a wall that lowers (a floor-lowering or ceiling-raising special), so the monsters can come out. A closet whose monsters can never reach the player only fills the kill count.
- Make sure the closet's monsters hear the player or are flagged ambush, as you want: a closet with an open path to the player wakes on the first shot.

Other ambush forms: monsters teleported in (monster-only teleport lines in a sealed pen, opened by the trigger), a floor that lowers to release them, walls that rise (ceiling up), or the lights going out (Chapter 14).

### Voodoo dolls

If a map has more than one player 1 start, only the last one spawns the player; every earlier one spawns a **voodoo doll**: a frozen copy of the player, linked to the real one. It cannot move by itself, but it triggers walk lines it is carried over, picks up items for the player, and passes any damage it takes on to the player.

Mappers use voodoo dolls as a scripting device: put a doll in a sealed room on a conveyor (Boom 253) that carries it over a series of walk lines, and each line fires an event in the real map after a fixed delay. Doors open and close on a timetable, waves of monsters arrive, a scene plays out. Crushing a doll kills the player, which some maps use as a failure condition. Voodoo dolls are powerful and fragile: test them in the source ports you target.

### Exits

| Special | Trigger | Effect |
| --- | --- | --- |
| 11 | S1 | Exit to the next map (the classic exit switch) |
| 52 | W1 | Exit when walking over the line |
| 51 | S1 | Secret exit |
| 124 | W1 | Secret exit, walk-over |
| 197 / 198 (Boom) | G1 | Exit / secret exit when shot |

In Doom II the secret exit of MAP15 leads to MAP31, the secret exit of MAP31 to MAP32, and both secret maps return to MAP16; a secret exit on any other map leads to the next map. MAP30's exit ends the game. UMAPINFO can redefine all of this, including the intermission texts (Chapter 3). Make exits obvious: an `EXIT` sign over the door, a distinctive switch room, a teleporter-like pad.

## Part V, Chapter 17: Workflow {#part-v-chapter-17-workflow}

### Choose a target first

Decide early which engines the map must run in, because that decides which specials and limits you have:

| Target | Run with | You may use |
| --- | --- | --- |
| Vanilla | Chocolate Doom | Original specials only; stay under the visplane, drawseg and blockmap limits |
| Limit-removing | Crispy Doom, any modern port | Original specials, any map size |
| Boom | dsda-doom or Woof! at `-complevel 9` | Generalized specials, scrollers, friction, deep water, transfers |
| MBF21 | dsda-doom or Woof! at `-complevel 21` | Boom plus MBF21 flags and DEHACKED extensions |
| UDMF (ZDoom) | GZDoom | Everything: slopes, 3D floors, scripting, polyobjects |

The **complevel** (compatibility level) tells PrBoom-family ports which engine's rules to imitate. A map tested only in GZDoom often breaks in Boom-family ports and the other way round, so test in the port you target.

### A typical session

1. **Sketch the layout** on paper or in the editor: the areas, the route, where the keys and locked doors go, where the player comes back (Chapter 18).
2. **Draw sectors** in the editor: rooms first as closed shapes, then subdivide for steps, lights, doors and details. Set floor and ceiling heights, flats and light per sector.
3. **Texture** the walls, then align them (auto-align along runs of lines, then fix steps, door tracks and lintels by hand).
4. **Add actions**: specials on lines, tags on sectors. Most editors show which sectors a line will move.
5. **Place things**: player starts, monsters by skill, weapons, ammo, health, keys, decorations.
6. **Build nodes and test** from the editor, starting at the spot you just changed.
7. **Run the map check** (unclosed sectors, missing textures, unknown textures, stuck things, lines without sidedefs) and fix everything it reports.

Part VIII walks through each of these steps in Ultimate Doom Builder.

### Testing

- **Play every skill level**, including pistol start: the player may arrive with nothing.
- **Use the cheats while building**: `IDDQD` (god mode), `IDKFA` (all weapons and keys), `IDCLIP` (walk through walls) to reach a spot quickly; `IDDT` twice on the automap shows every thing; `IDCLEV` jumps to a map. Then play it properly without them.
- **Use the source port's tools**: dsda-doom and Woof! show kill, item and secret counts and level time; GZDoom has a console and a map-check command.
- **Watch for soft-locks**: every drop you can fall into must have a way out or lead onward.
- **Record a demo** of a full run (`-record`) and play it back after later changes; desync shows that something in the map changed under the player.
- **Ask other players.** Mappers know their maps too well to see where a newcomer gets lost.

### Releasing a map

A release is a PWAD with the map(s), any new textures, flats, music and the info lumps, plus a text file with the title, the author, the target port and complevel, the maps included, credits for any resources you used (texture packs and music are other people's work), and the build time. Test the final file once more from a clean install with only the IWAD, so no missing resource slips through.

## Part V, Chapter 18: Designing a good map {#part-v-chapter-18-designing-a-good-map}

The mechanics of the earlier chapters make a map that works. These are the habits that make one people enjoy.

### Progression: keys and gates

Most Doom maps are a chain of **gates**: a locked door, a raised bridge, a lift that must be called. Each gate is opened by something found elsewhere: a key, a switch, a walk line.

```
start -> hub -> area A (blue key) -> blue door -> area B (yellow key)
                 ^                                     |
                 +----------- shortcut back -----------+
         -> yellow door -> area C (red key) -> red door -> exit
```

- **Show the gate before the key.** A player who has seen the blue door knows what the blue key is for.
- **Loop back.** After a key, open a shortcut to the hub (a door that opens from one side, a lift, a bridge), so the player does not walk the whole way back.
- **Check every gate for bypasses.** A running jump, a monster-lowered lift or a ledge reachable from a crate can skip a locked door. A gate area should sit more than 24 units above anything the player can jump from, or behind real walls.
- **Non-linear is good, lost is not.** Two or three open routes keep a map interesting; landmarks (a big window, a distinct light, a statue) and visible goals keep the player oriented.

### Soft-locks

A **soft-lock** is any state where the player is alive but can no longer finish the map: stuck in a pit with no way out, a one-way door closed behind them before the key, a lift whose switch is only on the other side, a stair builder that only works once from the wrong end. Check every drop, one-way door, W1 line and once-only switch: if the player does it at the wrong time or from the wrong side, can they still reach the exit?

### Monster placement

- **A quiet start.** Nothing should shoot the player in the first second. Start in a pocket out of sight of monsters.
- **Mix roles.** Hitscanners punish standing still, projectile monsters force dodging, melee monsters push the player back, big monsters anchor a fight. A few well-placed monsters with a mix of roles beat a crowd of one kind.
- **Use height and cover.** Monsters on ledges and in windows, behind bars, in the dark; cover for the player to use.
- **Make ambushes fair.** The player should be able to survive the surprise on first try with the weapons they have, and should see why it happened.
- **Respect the placement rules** from Chapter 7: no monster in a wall, none overlapping, enough headroom, nothing blocking a door.
- **Avoid door fights.** A big room full of monsters that sees the player at its entrance turns into a fight through the doorway. Keep the entrance out of most monsters' sight (cover, a bend, a raised floor), or let the room fill only once the player is inside (teleport-in rooms or wall closets, Chapter 30).
- **Grow the challenge** through the map and from map to map; in a series, later maps can take more and tougher monsters.

### Skill levels

The same map must play on all skills. Put the core monsters on every skill, add more on skill 3 and the toughest on skills 4–5 (Chapter 7). On easy, add health and ammo or remove the nastiest surprises. Test each skill at least once.

### Weapons, ammo and health

- **Pistol start**: assume the player begins with a pistol and 50 bullets. Give a shotgun early.
- **Weapons in order**: shotgun, chaingun or super shotgun, rocket launcher, plasma gun, BFG. A weapon should arrive just before the fights that need it.
- **Ammo**: enough to kill everything with the weapons available, plus a margin (about 20–50%); less on hard skills makes the map tense, too little makes it frustrating.
- **Health and armour** after big fights and before hard ones, not in the middle of an empty corridor. A soul sphere or megasphere is a fine secret reward.

### Looks

- **Theme**: pick a small palette of textures per area and use them consistently; contrast between areas helps navigation.
- **Detail with purpose**: trim on doors, light fixtures with light pools, supports under ledges, steps with step textures. Detail that hides the route or snags the player is worse than none.
- **Scale**: rooms and corridors in the sizes the player expects (Introduction). Very large empty areas look sparse; very tight ones are frustrating with monsters in them.
- **Readable gates**: doors look like doors, switches like switches, lifts like lifts, secret walls like walls with a subtle hint.

## Part VI, Chapter 19: What SLADE is {#part-vi-chapter-19-what-slade-is}

**SLADE** ("SLADE It's a Doom Editor") is the archive editor of the Doom community. A map editor works on one map; SLADE works on the whole file. It lists every lump in a WAD (or every file in a PK3 or folder), recognises what each one is from its content, and opens a matching editor for it. It is free, open source, and runs on Windows, Linux and macOS.

### What you use SLADE for

| Task | Where in SLADE |
| --- | --- |
| Look inside any WAD, PK3 or folder; add, delete, rename and reorder lumps | The archive tab: entry list and entry panel |
| Turn PNG images into Doom patches, flats and sprites with the right palette | Graphics panel, **Convert to…** |
| Set sprite and weapon offsets | **Modify Gfx Offsets** |
| Create and edit wall textures (`TEXTURE1`, `PNAMES`) | **Texture Editor** |
| Look at palettes, build colormaps | Palette panel |
| Write text lumps: `UMAPINFO`, `DEHACKED`, `SWANTBLS`, `MAPINFO`, `DECORATE` | Text panel with syntax highlighting |
| Build `ANIMATED` and `SWITCHES` | Compile a `SWANTBLS` text lump |
| Import sounds and music, convert WAV to Doom sound and MUS to MIDI | Audio panel and entry menu |
| Find unused or duplicated resources and lumps that override the IWAD | **Archive → Maintenance** |
| Start the archive in a source port | **Archive → Run Archive** |
| Edit maps | A built-in map editor. UDB is the more complete one, and this book uses UDB for maps |

Use SLADE for everything **except** drawing the map, and UDB for drawing it. A typical project has both open: UDB on the map WAD, SLADE on the resource WAD next to it.

### The window

- **Archive Manager** (left): open archives, recent files and bookmarks.
- **Archive tabs** (centre): each open archive gets a tab. On the left of a tab is the **entry list**: name, size, type and index. The type is detected from the content, not the name. On the right is the **entry panel** for the selected entry: an image view for graphics, a text editor for text, a player for audio, a hex view for anything unknown.
- **Toolbars and the right-click menu** follow the selection: graphics get a Gfx toolbar, text gets find and fold buttons, and the right-click menu offers the conversions that fit the selected entries.

Changes are kept in memory until you save the archive (**File → Save**); entries with unsaved changes are marked in the list, and **Revert** throws away the changes to one entry. SLADE has undo for most edits, but keep a copy of the file before big maintenance steps.

### The base resource archive

Most of what you add to a PWAD refers to the IWAD: textures use IWAD patches, graphics conversion needs `PLAYPAL`, a new `TEXTURE1` must contain all IWAD textures (Chapter 3). So the first thing to set up in SLADE is the **base resource archive**: **Edit → Set Base Resource Archive**, add your `DOOM2.WAD` (or Freedoom) to the list and select it. SLADE then:

- uses its palette for every graphics conversion and preview;
- shows IWAD patches and textures in the texture editor and patch browser;
- can import the IWAD's texture definitions into a new `TEXTURE1`;
- compares your archive with it in the maintenance tools.

### Archives: WAD, PK3, folder

| Archive | What it is | Use it for |
| --- | --- | --- |
| WAD | The classic flat list of lumps (Chapter 1) | Vanilla, Boom and MBF21 maps: what dsda-doom, Woof! and Chocolate Doom load |
| PK3 | A ZIP file with folders (`textures/`, `flats/`, `sprites/`, `maps/`, `music/` …) | ZDoom-family ports (GZDoom, UZDoom) and a few others; folders replace the markers |
| Folder | A directory on disk laid out like a PK3 | Working copies of PK3 projects, for example under version control |

For a Boom or MBF21 project, stay with WAD. Create one with **File → New Archive → WAD**.

### Working with entries

- **New Entry** (Archive menu or toolbar) creates an empty lump with a name you type. That is how you make markers: create `P_START`, `P_END`, `FF_START`, `FF_END` and so on as empty entries.
- **Import Files** adds files from disk; in a WAD each entry is named after its file, cut to 8 characters. Dragging files in from a file manager works too.
- **Move Up / Move Down** (or drag) changes the order. Order matters in a WAD: markers, map lumps and the frames of animations (Chapter 3) depend on it.
- **Rename**, **Rename Each** (a batch, one name per entry), **Delete**, **Export** (the raw lump) and **Export as PNG** (graphics).
- **Copy and paste** works between archives: textures, flats, sounds or a whole map (its marker and all its lumps) can be copied from one WAD into another.

A map in a WAD is a marker followed by its lumps (Chapter 2). SLADE recognises the marker as a map, shows its format and can open it in its own map editor. When you copy or move a map, take the marker and all its lumps together and never reorder the lumps inside it.

### Maintenance

**Archive → Maintenance** holds the clean-up tools for before a release:

| Tool | What it does |
| --- | --- |
| Remove Unused Patches | Deletes patches no texture uses |
| Remove Unused Textures | Deletes texture definitions no map in this archive uses (check that no other WAD of your project needs them) |
| Remove Unused Flats | Deletes flats no map in this archive uses |
| Check Duplicate Entry Names / Content | Lists entries that share a name or identical data |
| Remove Entries Duplicated from IWAD | Deletes lumps that are identical to the IWAD's: they only make the file larger |
| Check Entries Overridden from IWAD | Lists your lumps that replace IWAD lumps, so you can confirm each one is intended |

The right-click menu of a `TEXTURE1` entry adds **Find Texture Errors** (textures that refer to missing patches). Run the tools on a copy, then test the map again.

### Run Archive

**Archive → Run Archive** starts a source port with the archive loaded on top of the base resource. Add your ports once in the dialog (the executable and a parameters template), then pick one, the map to start on, and extra command line options such as `-complevel 9` or `-skill 3`. It is the quickest way to check a texture, a sound or a `UMAPINFO` change without going through the map editor.

## Part VI, Chapter 20: Graphics: patches, textures, flats and sprites {#part-vi-chapter-20-graphics-patches-textures-flats-and-sprites}

Doom draws with a 256-colour palette (Chapter 3). Every image you bring in ends up as palette indexes. SLADE does that conversion and stores the result in the formats the engine reads.

### Graphics formats

| SLADE format | Used for | Notes |
| --- | --- | --- |
| **Doom Gfx** | Patches, sprites, menu, status bar and intermission graphics | Column-based, with transparency and x/y offsets |
| **Doom Flat** | Floors and ceilings | Raw 64 × 64 (4096 bytes), no header, no transparency |
| PNG | Your source files; graphics for ports that read PNG directly | Keep the PNGs as sources, convert to the Doom formats for a Boom WAD |

SLADE shows the detected format in the entry list. A PNG imported into a WAD stays a PNG until you convert it. Some modern ports display PNG patches, but Doom Gfx and Doom Flat work in every port.

### Converting an image

1. Make or find the picture at its final size: power-of-two widths for wall patches (64, 128, 256), exactly 64 × 64 for flats. Smooth gradients and colours far from the Doom palette band and shift when reduced to 256 colours; adjust them in the source picture.
2. **Archive → Import Files** and pick the PNGs. Move them between the right markers (next section).
3. Select the entries, right-click → **Graphics → Convert to…** (also on the Gfx toolbar).
4. In the dialog pick the target format (**Doom Gfx** for patches and sprites, **Doom Flat** for flats) and the palette (the base resource's `PLAYPAL` by default), and say how transparency is handled: keep the PNG's alpha channel, or make one colour (often cyan, 0,255,255) transparent. Check the preview, then convert.
5. Look at the result at 100 % zoom: every pixel now has the nearest palette colour. If an area turns into the wrong colour family, fix the source picture rather than the palette.

The Gfx panel also has **Colour Remap** (replace a range of palette colours by another range: the classic way to make a red, blue or green variant of a texture), **Colourise**, **Tint**, **Mirror**, **Flip**, **Rotate** and **Crop**. They work on Doom Gfx directly, so you can make variants inside SLADE.

### Where graphics go: markers

| Kind | Markers | Name |
| --- | --- | --- |
| Patches (parts of wall textures) | `P_START` … `P_END` (or `PP_START`/`PP_END`) | Any 8 characters; textures refer to it through `PNAMES` |
| Flats | `FF_START` … `FF_END` (or `F_START`/`F_END`) | Any 8 characters; the name is what the map uses |
| Sprites | `SS_START` … `SS_END` (or `S_START`/`S_END`) | Four letters, frame letter, rotation digit, e.g. `POSSA1` |
| Colormaps (Boom) | `C_START` … `C_END` | Any 8 characters; the name is what a 242 line uses |
| Menu, status bar, intermission and title graphics | No markers | Fixed names, e.g. `TITLEPIC`, `INTERPIC`, `M_DOOM` |

Boom-family ports merge the `FF_` and `SS_` lists of PWADs with the IWAD's, so a PWAD can add a few flats or sprites without copying all of the IWAD's. Vanilla Doom cannot do that without merging tools; for Boom targets, use the double-letter markers and do not worry about it.

### Making a wall texture

A wall texture is a definition in `TEXTURE1` that places one or more patches on a canvas (Chapter 3). SLADE's **Texture Editor** edits `TEXTURE1`/`TEXTURE2` and `PNAMES` together.

**Once per project, set up the texture lumps:**

1. Open the resource WAD in SLADE and choose **Archive → Texture Editor**.
2. If the WAD has no texture definitions yet, SLADE asks how to create them. Choose **Import from Base Resource Archive**. That copies the IWAD's `PNAMES` and `TEXTURE1` (and `TEXTURE2` for Doom 1) into your WAD. Your `TEXTURE1` replaces the IWAD's completely, so it must hold the IWAD textures as well as yours; importing them keeps every stock texture working.
3. Save the archive.

**Adding a texture made of one patch** (the common case):

1. Import the PNG between `P_START` and `P_END` and convert it to Doom Gfx.
2. Right-click the patch → **Add to TEXTUREx**. SLADE adds the patch to `PNAMES` and creates a texture with the patch's name and size, the patch at 0,0.
3. Alternatively, in the Texture Editor, use **New Texture from Patch** and pick the patch in the patch browser, which shows the patches of your archive and of the base resource.

**Building a composite texture** (several patches on one canvas):

1. In the Texture Editor, **New Texture**: name (up to 8 characters), width and height. For vanilla, keep heights at 128 or less and use powers of two; Boom-family ports accept other sizes, but a texture only tiles cleanly vertically when its height is a power of two.
2. **Add Patch**: pick a patch, then drag it on the canvas or type its x and y position. Add more patches; the patch list sets their drawing order (**Bring Forward**, **Send Back**).
3. This is how you make new textures from IWAD art without drawing anything: a door patch with a coloured strip on each side becomes a key door, a switch panel set into a wall patch becomes a switch texture of the size you need.
4. Save in the Texture Editor (that writes `TEXTURE1` and `PNAMES` into the archive), then save the archive.

The patch's own offsets do not matter inside a texture; only its position on the canvas counts. In vanilla, a middle texture on a two-sided line must be a single-patch texture (Chapter 5); in Boom-family ports any composite works.

### Making a flat

1. Make a 64 × 64 PNG. Flats in this format are always exactly that size.
2. Import it between `FF_START` and `FF_END`, convert it to **Doom Flat**.
3. The entry name is the flat name you pick in UDB. To animate flats, see Chapter 32.

Flats tile on a fixed 64-unit world grid, so a flat with a strong pattern must match at its edges. Check it tiled in UDB's visual mode.

### Sprites and offsets

A sprite's **offsets** decide where it stands. The x offset is the horizontal centre (usually half the width); the y offset is how far the top of the image is above the floor (usually the image height, minus a few pixels so the feet sink into the floor). Select the sprite and use **Modify Gfx Offsets**: it has automatic settings for monsters, projectiles and weapons. You can also drag the image in the graphics view with offsets shown. Patches used in textures ignore offsets; sprites, weapon graphics and status bar graphics depend on them.

A sprite on its own only replaces an existing sprite of the same name. A new decoration or monster needs `DEHACKED` (or, in ZDoom-family ports, `DECORATE` or ZScript) to tell the engine which sprite it uses.

### Palettes and colormaps

Open `PLAYPAL` and SLADE shows its 14 palettes. You rarely change the palette: every IWAD graphic was drawn for it. What you do need for Boom's deep water and fog are extra **colormaps** (Chapter 3): tables that map each colour to a tinted, darker one. The palette panel's **Generate Colormaps** builds such tables from the palette; a tinted colormap is the "underwater" look. Put the lump between `C_START` and `C_END` and give it an 8-character name such as `WATERMAP`; that name goes into a 242 line's texture slot (Chapter 31).

## Part VI, Chapter 21: Text, sound and music lumps {#part-vi-chapter-21-text-sound-and-music-lumps}

### Text lumps

Any lump that holds text opens in SLADE's text editor, with syntax highlighting for the formats SLADE knows (`MAPINFO`, `DECORATE`, ZScript, `ANIMDEFS`, ACS and more), find and replace, and code folding. To create one, use **New Entry**, give it the lump name, and type. The text lumps that matter for Boom and MBF21 maps:

| Lump | What it does | Chapter |
| --- | --- | --- |
| `UMAPINFO` | Map names, music, sky, next and secret maps, intermission texts, boss actions, episodes | 33 |
| `DEHACKED` | Changes thing properties, weapons, frames and text strings (MBF21 adds flags and actions) | 3 |
| `SWANTBLS` | Text source for `ANIMATED` and `SWITCHES`, compiled by SLADE (the game never reads it) | 21, 32 |
| `MUSINFO` | Lets ports change the music during a map when the player enters an area | — |
| `COMPLVL` | Tells dsda-doom and Woof! which compatibility level to use, e.g. `boom` or `mbf21` | 35 |

ZDoom-family ports read `ZMAPINFO`, `DECORATE`, ZScript, `ANIMDEFS` and `TEXTURES` instead. They are out of scope here, but SLADE edits all of them, and **Convert to ANIMDEFS** and **Convert to TEXTURES** translate the Boom lumps if a project later moves to GZDoom.

### ANIMATED and SWITCHES

Boom reads animated textures and switches from two binary lumps (Chapter 3). You do not write them by hand: you write a text lump named `SWANTBLS`, and SLADE compiles it.

```
# Animations: speed in tics per frame, LAST name, FIRST name
[FLATS]
8   MYLAVA4  MYLAVA1
[TEXTURES]
8   MYFALL3  MYFALL1

# Switches: game, OFF texture, ON texture
# game 1 = every version of Doom, 2 = registered Doom 1 and Doom II, 3 = Doom II only
[SWITCHES]
3   SW1MYTEC SW2MYTEC
```

Select the `SWANTBLS` entry, right-click → **Compile to SWITCHES and ANIMATED**. SLADE writes both binary lumps into the archive. It also works the other way: select existing `ANIMATED` and `SWITCHES` lumps and **Convert to SWANTBLS** to get an editable text version.

Rules:

- An animation runs through every texture or flat **between** the first and the last, in definition order: `TEXTURE1` order for textures, entry order between the markers for flats. Keep the frames consecutive and in order.
- Your `ANIMATED` replaces the built-in list, so it must also list the stock animations you still want. Chapter 32 gives the complete stock list.
- Your `SWITCHES` replaces the built-in switch list too. Only add a `SWITCHES` lump when you add switches, and include the stock pairs: the easiest way is to take `SWITCHES` from a Boom-compatible texture pack or an existing Boom WAD, **Convert to SWANTBLS**, and add your pairs to it.

### Sound effects

Doom sounds are `DS` lumps in the Doom sound format (8-bit mono with a short header). Import a WAV, then right-click → **Audio → Convert WAV to Doom Sound**. Use 11025 Hz, mono, 8-bit for vanilla; Boom-family ports accept other rates. The name decides which sound it replaces (`DSPISTOL` is the pistol). A sound for a new thing also needs `DEHACKED` (or `SNDINFO` in ZDoom-family ports).

### Music

A map's music is a `D_` lump: by default `D_RUNNIN` for MAP01, `D_STALKS` for MAP02 and so on, or any name you assign with `UMAPINFO` (Chapter 33).

- Doom's own music format is **MUS**. SLADE plays MUS and MIDI and can **Convert MUS to MIDI**.
- dsda-doom, Woof!, PrBoom+ and GZDoom play **MIDI** lumps directly, and most of them OGG, MP3 and module formats too. For a Boom or MBF21 release, MIDI is the safe choice. For vanilla, convert MIDI to MUS with a separate tool.
- Import the `.mid` file and rename the entry to `D_` plus up to six characters.

Music in Doom releases is often by other people: credit the composer in the release text (Chapter 35).

## Part VII, Chapter 22: What Ultimate Doom Builder is, and setting it up {#part-vii-chapter-22-what-ultimate-doom-builder-is-and-setting-it-up}

**Ultimate Doom Builder** (UDB) is the most widely used Doom map editor. It descends from Doom Builder 2 and GZDoom Builder, is free and open source, and edits every map format of Chapter 1's table: Doom, Boom, MBF21, Hexen format and UDMF, for Doom, Heretic, Hexen and Strife. You draw the map top-down in 2D, check and texture it in a 3D view that looks like the game, and launch a source port to test it, all from one window.

UDB is a Windows program. On Linux it runs natively through Mono (the project offers a Flatpak); the Mono interface does not always follow the desktop's font and scaling settings. Some features are only there in some formats: slopes, 3D floors and scripts need a ZDoom-family or UDMF configuration, and this book does not use them.

### What UDB can do

| Area | What you get |
| --- | --- |
| 2D editing | Vertices, Linedefs, Sectors and Things modes; drawing lines, rectangles, ellipses, curves and grids; automatic sector creation, splitting and merging; move, rotate, scale and flip of any selection; copy and paste between maps; prefabs |
| 3D editing | Visual mode: walk the map, change textures, offsets, heights and light directly on the surfaces you see |
| Properties | Dialogs for linedefs, sidedefs, sectors and things, with a browser for every action, effect, texture, flat and thing type the target port knows, including Boom generalized types |
| Helpers | Make Door, gradients for light and heights, Stair Sector Builder, bridge mode, find and replace, tag tools, auto-align |
| Checks | Map analysis (unclosed sectors, missing textures, stuck things, unknown actions …), Visplane Explorer, Sound Propagation mode, Tag Explorer, Blockmap and Reject viewers |
| Testing | Builds nodes and starts your source port on the map, optionally from the spot you are looking at |

### Game configurations

UDB knows what a target port supports through a **game configuration**: the map format, the list of linedef actions and sector effects, thing types, flag names and the default textures. The ones you need for this book:

| Configuration | Use it for |
| --- | --- |
| Doom: Doom 2 (Doom format) | Vanilla and limit-removing maps |
| Boom: Doom 2 (Doom format) | Boom maps (complevel 9): generalized actions, scrollers, friction, deep water, transfers |
| MBF21: Doom 2 (Doom format) | MBF21 maps (complevel 21) |
| DSDADoom: Doom 2 (UDMF) | UDMF maps for dsda-doom |
| GZDoom / UZDoom: Doom 2 (UDMF) | ZDoom-family maps with slopes, 3D floors, scripts |

"Doom 2" in the name means MAPxx map names; there are "Doom (Doom format)" variants for ExMy. Pick the one that matches the port you target (Chapter 17); the configuration decides which actions UDB offers, so a Doom-format configuration simply has no Boom specials in its lists.

### Setting up, once

Open **Tools → Game Configurations** (F6). For the configuration you will use:

1. **Resources** tab: add your IWAD (`DOOM2.WAD`). Resources listed here are loaded for every map in this configuration. Texture packs you use in every project can go here too.
2. **Nodebuilder** tab: the node builders for saving and for testing. For Doom and Boom formats UDB defaults to ZenNode; ZDBSP and ELFBSP are also included. The defaults are fine; for very large maps pick a builder that writes extended nodes and a port that reads them.
3. **Testing** tab: the **Application** (path to `dsda-doom`, `woof`, `gzdoom` …), the **Skill Level**, and the **Parameters**. Turn on **Customize parameters** to add `-complevel 9` for a Boom map or `-complevel 21` for MBF21. The parameters are a template: `%WP` is the IWAD path, `%AP` the extra resources, `%F` the map file, `%L1`/`%L2` the map numbers for `-warp`, `%S` the skill and `%NM` becomes `-nomonsters` when testing without monsters.
4. **Textures** tab: texture sets, filters for the texture browser (for example "Doors", "Switches", or one set per texture pack).

**Tools → Preferences** (F5) holds editor settings: colours, the 3D view's field of view and mouse speed, and under **Controls** every key binding. The keys in this book are UDB's defaults; change any of them there. Many mappers bind the 3D view's movement to W, A, S, D; the default is E, S, D, F.

### Creating, opening and saving maps

- **File → New Map** (Ctrl+N): pick the game configuration, the map name (`MAP01` …), and extra resources for this map only (your project's resource WAD with textures).
- **File → Open Map** (Ctrl+O): open a WAD; UDB lists the maps in it and lets you choose the configuration and resources.
- **File → Save Map** (Ctrl+S) writes the map into its WAD and builds nodes. **Save Map As** (Ctrl+Shift+S) writes a new WAD; **Save Map Into** (Ctrl+Shift+Alt+S) adds the map to an existing WAD without touching its other lumps, which is how you collect several maps in one file.
- **Edit → Map Options** (F2): change the map name, the configuration and this map's resources later. A resource can be excluded from the test command line, for example a texture WAD you will merge into the release yourself.

Resources are loaded in list order; later ones override earlier ones, exactly like PWADs on the command line. Put your texture WAD after the IWAD.

### The window

- **The map view**: the 2D drawing, or the 3D view in visual mode.
- **The toolbar**: file buttons, the editing modes, view modes (wireframe, brightness, floor or ceiling textures), grid and snapping toggles, the test button with its skill selector, and buttons that belong to the current mode.
- **The info panel** at the bottom: shows the highlighted vertex, line, sector or thing in detail (textures with previews, heights, tags, action). Toggle it with the backquote key (`` ` ``).
- **The status bar**: hints for the current mode, the grid size, zoom and cursor position.
- **Docker panels** at the side: Undo/Redo history, Tag Explorer, Comments and others, depending on the plugins.

### Navigating in 2D

| Action | Default key |
| --- | --- |
| Zoom | Mouse wheel |
| Pan | Hold Space and move the mouse, or the arrow keys |
| Centre the whole map | Home |
| Grid smaller / larger | `[` / `]` |
| Grid on or off | Alt+G |
| Highlight on or off | H |
| Show what a line triggers (event lines) | I |
| Map Options / Game Configurations / Preferences | F2 / F6 / F5 |

The grid size matters: textures and flats line up on 8, 16, 32 and 64 (Chapter 1). Draw rooms on 64 or 32, details on 8 or 16. Snapping to the grid is on by default; a toolbar button toggles it.

## Part VII, Chapter 23: Drawing and editing in 2D {#part-vii-chapter-23-drawing-and-editing-in-2d}

UDB has a mode for each record of Chapter 2. The mode decides what the mouse highlights and selects; most commands work on the selection, or on the highlighted element when nothing is selected.

| Mode | Key | You work on |
| --- | --- | --- |
| Vertices | V | Points: move, merge, insert, delete |
| Linedefs | L | Lines: flags, actions, textures, flipping, splitting |
| Sectors | S | Areas: heights, flats, light, effects, tags; joining and merging |
| Things | T | Player starts, monsters, items, decorations |
| Visual mode | W | The 3D view (Chapter 25) |

### Selecting

- **Click** an element to toggle it in the selection; click several to select several. **C** clears the selection.
- **Drag a rectangle** in an empty spot to select everything inside it.
- **Drag a highlighted element** to move it, together with the rest of the selection.
- **Right-click** an element to open its properties dialog (Chapter 24). With a selection, the dialog edits all selected elements at once; fields that differ stay empty and are left alone.
- **Shift+1** / **Shift+2** in Linedefs mode select only one-sided / two-sided lines from the current selection.
- **Groups**: Ctrl+1 … Ctrl+0 stores the selection as a group, 1 … 0 recalls it. Handy for a door and its switch, or all lights of a room.

### Drawing

Draw sectors as closed shapes; UDB creates the sectors, linedefs and sidedefs for you and splits the sectors you draw across.

1. Start drawing with **Insert** (in Vertices, Linedefs or Sectors mode) or **Ctrl+D**.
2. **Left-click** to place points. Each point snaps to the grid and to nearby vertices and lines.
3. Close the shape by clicking the first point again: UDB finishes and makes a sector. Or **right-click** to finish an open line chain. **Backspace** removes the last point; **Esc** cancels.

What happens to the new lines depends on where you draw:

- A closed shape in the void becomes a **new sector** with default heights, flats and textures (set the defaults in the sector drawing options).
- A closed shape inside an existing sector becomes a **sector inside that sector**: a pillar base, a light pool, a pool.
- A line chain drawn from one wall of a sector to another **splits** the sector in two. That is how you divide a room into a step, a doorway or a window.
- Lines drawn over existing vertices and lines **merge** with them (auto-merge), so the map stays connected.

Shape tools for the same job:

| Tool | Key | Notes |
| --- | --- | --- |
| Draw rectangle | Ctrl+Shift+D | Drag a rectangle; Shift+wheel adds subdivisions, Ctrl+wheel bevels the corners |
| Draw ellipse | Shift+Alt+D | Shift+wheel sets the number of sides; good for round rooms and pillars |
| Draw curve | Ctrl+Alt+D | Smooth curves from control points |
| Draw grid | Toolbar, with the other drawing tools | A grid of sectors in one go: floor tiles, a chessboard, a field of pillars |

### Changing geometry

| Command | Key | What it does |
| --- | --- | --- |
| Edit selection | E | Move, rotate, scale and flip the selection with handles; also used to place pasted geometry |
| Copy / cut / paste | Ctrl+C / Ctrl+X / Ctrl+V | Works within a map and between maps; pasted geometry is placed with the mouse |
| Delete | Del | Removes the element; in Sectors mode it removes the sector and its lines |
| Dissolve | Backspace | Removes a vertex or line but joins what was on both sides (removing a vertex in the middle of a wall makes one straight line of two) |
| Insert vertex | Insert in Vertices mode | A vertex placed on a line splits the line |
| Flip linedefs | F | Reverses the line direction and swaps its sides (Chapter 4) |
| Flip sidedefs | Shift+F | Swaps front and back sides without moving the line |
| Join sectors | J | The selected sectors become one sector; the lines between them stay |
| Merge sectors | Shift+J | Like join, but the lines between them are removed |
| Make sector | M | Click inside any closed area of lines to make it a sector, or repair its sidedefs |
| Make door | Shift+D | Turns the selected sectors into doors (Chapter 28) |
| Bridge mode | Ctrl+B | Builds a strip of sectors between two selected line chains: curved bridges and ramps |
| Gradient brightness / floors / ceilings | G / Ctrl+G / Shift+G | Spreads light or heights evenly from the first to the last selected sector |
| Copy / paste properties | Ctrl+Shift+C / Ctrl+Alt+V | Copies a sector's or line's settings to others; Ctrl+Shift+V asks which properties to paste |
| Undo / redo | Ctrl+Z / Ctrl+Y | Unlimited history in the Undo panel |

**Joining** is how you make one sector of separate pieces that move together, for example several pillars that lower at once. **Gradients** are the quick way to make smooth light falloff or a ramp of steps: select the sectors in order, set the first and last by hand, press G (or Ctrl+G for floors).

**Prefabs** store a piece of map (a door with frames, a switch recess, a lift) in a file: select it and use **Prefabs → Create From Selection**, then insert it later with Ctrl+P (P repeats the last one).

### Things mode

- **Insert** places a thing at the mouse, of the type you placed last. Right-click opens the dialog to change its type, angle and flags (Chapter 24).
- **Shift+L** points the highlighted thing towards the cursor; **Ctrl+Shift+A** aligns things to the nearest wall.
- The **Things filter** on the toolbar shows only some things: by category (monsters, items), or by flags, such as only the things present on one skill. Use it to check what a player sees on each difficulty (Chapter 34).
- Things snap to the grid like everything else. For decorations, a 16 or 8 grid is enough; turn snapping off for fine placement.

### Find and replace

**Find and replace** (F3) searches the map for a texture, flat, thing type, action, tag, sector effect or index, selects the results and can replace them. Use it to swap one texture for another across a whole map, to find every line with a given tag, or to find every thing of a type.

## Part VII, Chapter 24: Properties, actions and tags {#part-vii-chapter-24-properties-actions-and-tags}

Everything the theory half stores in records (Chapters 4 to 7) is set in four dialogs. Open them with a right-click on an element, or on a selection to edit all of it at once.

### The linedef dialog

- **Action**: the linedef special. Type the number, or click the button next to it to open the **action browser**. Its **Predefined Actions** tab lists every special of the configuration by category (Door, Floor, Lift, Stairs, Teleport, Exit, Scroll, Transfer …) with its trigger letters: **W** walk over, **S** switch, **G** gunfire, **D** door, **1** once only, **R** repeatable. A filter field finds actions by name. In a Boom or MBF21 configuration a second tab, **Generalized Actions**, builds a generalized number: pick the category (Floor, Ceiling, Door, Locked Door, Lift, Stairs, Crusher) and choose the trigger, speed, target, direction, model, change, crush, delay or lock from drop-downs. UDB composes the number (Chapter 10).
- **Tag**: the tag the action works on. **New** picks an unused tag number; **Unused** shows the next free one. Give the sector the same tag in the sector dialog.
- **Flags**: Impassable, Block Monsters, Double Sided (UDB sets it for you), Upper Unpegged, Lower Unpegged, "Shown as 1-sided on automap" (the secret flag), Block Sound, "Not shown on automap", "Initially shown on automap", and in Boom "Pass use action".
- **Front side / Back side**: the upper, middle and lower textures with previews (click one to open the texture browser), the x and y offsets, and the sector index each side faces.

### The sector dialog

- **Floor height, Ceiling height**, and the resulting **Sector height**; a height offset field changes many sectors by the same amount.
- **Floor and ceiling flats** with previews and the flat browser.
- **Brightness** (light level).
- **Special** (the sector effect): type the number or open the **effect browser**. In Boom and MBF21 configurations, its **Generalized Effects** tab combines the light effect with the damage (5, 10 or 20 per second), secret, friction and push/pull bits (Chapter 6).
- **Tag**, with the same New / Unused buttons.

### The thing dialog

- **Thing type**: a browser grouped by category (Players, Monsters, Weapons, Ammunition, Health and armour, Powerups, Keys, Decoration, Obstacles, Light sources, Teleports) with a preview sprite.
- **Angle**: a dial or a number; things face the arrow shown in the map view.
- **Flags**: Easy, Medium, Hard (the skill bits of Chapter 7), Ambush players, Multiplayer only, and in Boom/MBF configurations the Boom and MBF flags (not in deathmatch, not in co-op, friendly).
- **Position**: x and y; in formats with a height field, z too.

New things get the default flags (all three skills) unless you change the defaults; a thing with no skill flags never appears.

### Seeing what is connected

- Hovering over a line with an action shows, with highlighting on (H), the sectors it acts on; hovering over a tagged sector shows the lines that act on it.
- **Event lines** (I) draws arrows from each action line to its target sectors and teleport destinations, across the whole map.
- The **Tag Explorer** panel lists every tag and action in the map; click an entry to jump to it. Use it to find a line whose tag no sector has, which does nothing.

## Part VII, Chapter 25: Visual mode {#part-vii-chapter-25-visual-mode}

Visual mode (W) shows the map in 3D, roughly as the game draws it, and lets you edit what you look at. It is where you do texturing, alignment, light and most height work. Press W again to go back to the 2D mode you came from.

### Moving

| Action | Default key |
| --- | --- |
| Look | Mouse |
| Forward / back / left / right | E / D / S / F (rebind to W A S D in Preferences if you prefer) |
| Faster | Hold Shift |
| Walk with gravity or fly | G toggles gravity |
| Start the 3D camera at a chosen spot | Ctrl+W in 2D mode places the visual-mode camera |
| Show things | T |
| Full brightness on or off | B |
| Enhanced rendering effects | Tab |

### Editing surfaces

Point the crosshair at a wall part, floor or ceiling. What you aim at is highlighted, and the keys act on it (or on all selected surfaces).

| Action | Default key |
| --- | --- |
| Select / add to selection | Left-click |
| Properties of the line or sector | Right-click |
| Choose a texture or flat from the browser | Ctrl+right-click |
| Copy the texture | Ctrl+C |
| Paste the texture | Middle-click |
| Paste the texture over all connected surfaces with the same texture | Shift+middle-click |
| Copy / paste texture offsets | Shift+C / Shift+V |
| Reset offsets | Shift+R |
| Move the texture by 1 / 8 / grid size | Arrow keys / Shift+arrows / Ctrl+arrows |
| Auto-align along connected walls, x / y / both | A / Shift+A / Ctrl+A |
| Toggle lower unpegged / upper unpegged | L / U |
| Toggle the middle texture on a two-sided line | M |
| Raise / lower the floor or ceiling by 8 | Mouse wheel |
| … by 1 | Shift+wheel |
| Raise / lower to the next neighbouring height | Page Up / Page Down |
| Brighter / darker by 8 | Ctrl+wheel |
| Copy / paste all properties | Ctrl+Shift+C / Ctrl+Alt+V |
| Insert a thing where you aim | Insert |

**Auto-align** is the most useful key in visual mode. Aim at a wall whose texture is right, press A: UDB walks along the connected walls with the same texture and sets each x offset so the pattern continues around corners (Chapter 5). Shift+A does the same for the y offset, which lines up horizontal stripes across walls of different heights.

### A texturing routine

1. In 2D, select a room's sectors and set floor and ceiling flats in the sector dialog.
2. In visual mode, aim at one wall, Ctrl+right-click, pick the main wall texture. Then Shift+middle-click with that texture copied (Ctrl+C) on the other walls, or select them all and paste once.
3. Press A on the first wall to align the run.
4. Texture the details: step faces (lower textures), lintels (upper textures), door tracks, switch recesses. Use L and U so step faces and lintels continue the wall pattern (Chapter 5).
5. Set light: Ctrl+wheel on floors under lamps, darker in corners.

UDB draws a missing texture (a wall part the engine would show as a hall-of-mirrors smear) with a warning pattern in visual mode; fix every one you see.

## Part VII, Chapter 26: Checking, exploring and testing {#part-vii-chapter-26-checking-exploring-and-testing}

### Map analysis

**Map analysis** (F4) runs a set of checks and lists the problems; click one to jump to it, many have a fix button. The checks include:

| Check | Finds |
| --- | --- |
| Closed sectors | Sectors whose lines do not form closed loops: the most important check (Chapter 6) |
| Line references, overlapping lines and vertices | Lines without front side, two-sided lines without back side or flag, lines on top of each other, vertices on top of vertices or lines |
| Missing textures and flats | Wall parts the engine would draw as smears |
| Unknown textures, flats, things and actions | Names the loaded resources do not have, numbers the configuration does not know |
| Stuck things | Things inside walls or overlapping each other (Chapter 7) |
| Short linedefs, stray vertices, off-grid vertices | Geometry clutter that causes rendering and collision bugs |
| Missing activations, unused textures and things | Actions with no trigger, leftovers |
| Map size | Maps too large for the engine's coordinate range |

Run it before every test session and fix everything except warnings you understand.

### Explorers

- **Visplane Explorer** (Mode menu or toolbar) colours the map by how many visplanes, drawsegs and sprites the vanilla renderer needs at each spot (Chapter 8). Only relevant for vanilla and Chocolate Doom targets; red areas would crash or glitch there.
- **Sound Propagation mode** shows how far a gunshot's sound travels from a sector, through open lines and block-sound lines (Chapter 9). Use it to check that a monster closet stays asleep, or that a whole wing wakes as intended.
- **Tag Explorer** (docker panel) lists all tags and actions (Chapter 24).
- **Blockmap and Reject explorers** show the derived lumps of Chapter 8, mainly for curiosity and debugging.

### Testing

- **Test map** (F9) saves a temporary copy, builds nodes and starts the port from the Testing tab with the toolbar's skill.
- **Test from current position** (Ctrl+F9) starts the player where the 3D camera or the mouse is: test a new room without walking to it.
- The toolbar's **test with monsters** toggle adds `-nomonsters` when off: use it to check architecture and routes.
- Test in the port and complevel you target (Chapter 17). The Testing parameters decide that; check them once per project.

### Saving and versions

UDB writes the map lumps, builds nodes and leaves other lumps in the WAD alone. Keep the map WAD and the resource WAD separate while working (Chapter 35 merges them). UDB makes backup copies when saving (see Preferences), but keep your own versions too: a dated copy per day, or the WAD under version control.

## Part VIII, Chapter 27: A first map from start to finish {#part-viii-chapter-27-a-first-map-from-start-to-finish}

This chapter builds a small complete map in UDB: two rooms, a corridor, a door, monsters, items and an exit. The recipes in the following chapters add one feature at a time to a map like this. Texture names are from `DOOM2.WAD`.

### 1. A new map

1. **File → New Map**. Configuration **Boom: Doom 2 (Doom format)**, level name `MAP01`. Check that the Resources list contains your IWAD (it comes from the game configuration, Chapter 22).
2. In the sector drawing options (sector defaults), set floor 0, ceiling 128, floor flat `FLOOR4_8`, ceiling flat `CEIL3_5`, light 160, wall texture `STARTAN3`. Every sector you draw now starts with these.
3. Set the grid to 64 with `[` and `]`.

### 2. The first room

1. Press S for Sectors mode, then Ctrl+Shift+D (draw rectangle). Drag a rectangle 512 × 512.
2. Right-click it: the sector dialog shows floor 0, ceiling 128. Raise the ceiling to 192 for a bigger feel; set light 176.
3. Press W to look at it in 3D, then W again to return.

### 3. A corridor and a second room

1. Draw a second rectangle 512 × 384 a short distance east of the first, leaving a gap of 256.
2. Draw the corridor: a rectangle 128 wide from the first room's east wall to the second room's west wall, overlapping both walls by a grid step. UDB splits the walls where the corridor meets them and merges the new lines with them: the walls there become two-sided lines between the rooms and the corridor.
3. Right-click the corridor: ceiling 128. The rooms are taller, so their sides of those openings now show an upper texture strip above the corridor; set it to `STARTAN3` in visual mode if UDB has not.

### 4. A door in the corridor

1. Grid 16. In Sectors mode draw a line across the corridor 16 units from the second room's wall and another one at the wall itself: draw from one side wall of the corridor to the other with Insert, click, click, right-click. Each line splits the corridor. The 16-deep piece is the door.
2. Select the door sector and press **Shift+D** (Make Door). Choose the door texture (`BIGDOOR2`), track texture (`DOORTRAK`) and ceiling flat; keep **apply action specials**. UDB lowers the ceiling onto the floor, puts the door texture on the faces, the track texture on the sides with lower unpegged, and special 1 (DR) on the faces. Chapter 28 explains each part.

### 5. Player start, monsters, items

1. Press T for Things mode. In the first room, press Insert, right-click the new thing, choose **Players → Player 1 start**, angle 0 (east).
2. Add monsters in the second room: two **Imps** and three **Zombiemen**. Keep them out of the start's line of sight (Chapter 18). Give one imp only the **Hard** flag and one zombieman only **Medium** and **Hard** for skill variety.
3. Add a **Shotgun** and a **Box of shells** in the first room, a **Stimpack** in the corridor.

### 6. An exit

1. In the second room's far wall, draw a recess: a sector 64 wide and 16 deep set into the wall (draw it as a rectangle outside the wall that overlaps the wall line, so it joins the room). Ceiling 72.
2. In visual mode, put `SW1EXIT` on the recess's back wall (a one-sided line: middle texture) and align it so the switch fills the recess.
3. In 2D, right-click that back line: action **11 Exit Level** (S1).
4. Mark it: a brighter light in the recess (Ctrl+wheel on its floor in visual mode) and a distinct texture around it. The `EXITSIGN` texture is 64 × 16: it fits as the upper texture of a lintel exactly 16 tall, for example over a doorway into a small exit room.

### 7. Check and test

1. **F4**, run map analysis. Fix unclosed sectors, missing textures and stuck things.
2. **F9** to play it. Walk through, open the door, fight, press the exit.
3. Save with Ctrl+S as `mymap.wad`.

That is a complete, playable map. Everything else is more of these steps: sectors with heights, textures, actions with tags, and things.

## Part VIII, Chapter 28: Doors, keys and switches {#part-viii-chapter-28-doors-keys-and-switches}

### A door by hand

Make Door does the work, but you should know what it sets (Chapter 11):

1. **Slab**: a sector 8–16 deep across the passage. Ceiling = floor.
2. **Faces**: the two lines between the slab and the passage. Special **1** (DR, open-wait-close), tag 0, back side on the slab. If a face points the wrong way (front side on the slab), select it and press F to flip it. Upper texture on the passage side: the door graphic, `BIGDOOR2` (128 wide), `DOOR3` (64 wide). No middle texture.
3. **Tracks**: the slab's side walls, one-sided. Texture `DOORTRAK`, **lower unpegged** so it does not move with the door.
4. **Ceiling flat** of the slab: what you see on the underside when it is open (`FLAT20` or `CEIL5_2`).
5. **Frames** (optional): a sector 8–16 deep each side, with ceiling at the door's open height (for example 112 for a 128 wide `BIGDOOR`), so the door opens to 108 and the lintel shows above. Give their ceiling a light or metal flat.

To align the door texture, in visual mode aim at a face and press Shift+R (reset offsets); for a 64-wide door in a 64 opening that is all. For a 96-wide opening with a 128 texture, set the x offset to 16 to centre it.

### A door that stays open, a fast door

- Special **31** (D1): opens and stays.
- **117** / **118**: the blazing (fast) versions of 1 and 31. Good for doors in combat areas.

### Key doors

1. Build a door as above.
2. Set the faces to **26** (blue), **27** (yellow) or **28** (red) for open-wait-close, or **32** / **34** / **33** to stay open.
3. Mark it: give the frame's side walls (or the track walls) `DOORBLU`, `DOORYEL` or `DOORRED`, the 8-wide coloured strips, with lower unpegged. For a door 16 deep with no frames, put the strips on the slab's track walls instead of `DOORTRAK`.
4. Place the key: Things mode, **Keys → Blue keycard** (5) or **Blue skull key** (40). Either one opens all blue doors.
5. Show the door before the key (Chapter 18).

A Boom alternative: **Generalized Actions → Locked Door**: choose the trigger, speed, kind, which key ("any", "all three", a specific colour, card or skull or either).

### A switch that opens a door elsewhere

1. Build the door slab; it needs no faces with specials (or give them 1 as well, so it can be opened by hand later).
2. Select the slab sector, open its dialog, **Tag → New**. Note the number, say 3.
3. Build a switch recess near where the player will be: a sector 64 wide, 8–16 deep, ceiling 128 above its floor (switch textures are 64 × 128 with the button in the lower half), set into a wall.
4. On the recess's back wall (one-sided) put `SW1BRCOM` or another switch texture as the middle texture.
5. Right-click that back line: action **103** (S1 Open Door, stays open), tag 3.
6. Make the result visible: place the switch where the door is in view, or put a window between them (Chapter 14).

With highlighting on, hovering over the switch line now highlights the door; I shows the event line.

### A switch that does something else

The same three steps work for any tagged action: tag the target sector, put the action on the switch line with the same tag.

| You want | Action on the switch |
| --- | --- |
| Lower a pillar or wall into the floor | 23 (S1 Floor lower to lowest) or 102 (to highest neighbour) |
| Raise a bridge | 18 (S1 Floor raise to next higher) |
| Lights on | 138 (SR Light to 255) or 13 (W1) for a walk line |
| Start a lift | 62 (SR) |
| Exit | 11 (S1) |
| Repeatable versions | Pick the SR variant in the action browser |

### A secret door

1. Build a door in a wall the player sees as plain wall. Give the face's upper texture the **wall's own texture**, not a door texture.
2. Align it exactly with the wall around it: in visual mode, Shift+C on the wall next to it (copy offsets) and Shift+V on the face, or use A to auto-align the run. Without alignment the door shows as a seam.
3. Set the faces' flag **"Shown as 1-sided on automap"** so the automap shows a wall, and use special **31** (D1, stays open) so the player does not get shut in.
4. Give the tracks a texture that fits the inside, lower unpegged.
5. Leave a fair hint: a slightly different light in the doorway sector, a crack, a texture that differs in one tile.
6. Put the secret sector (Chapter 30) behind it.

### A one-way door

Give only the face on the side it should open from a special; leave the other face at action 0. Check the map for soft-locks: the player must never need to go back through it.

### A shootable door or switch

Special **46** (GR, open door, stays) on a wall or target the player shoots, tag = door sector. Use a texture that looks like a target, for example a switch texture or a skull. Only hitscan weapons (pistol, shotgun, chaingun) trigger it. Boom adds gun-triggered generalized actions of any kind.

## Part VIII, Chapter 29: Lifts, stairs, bridges and crushers {#part-viii-chapter-29-lifts-stairs-bridges-and-crushers}

### A lift

```
        lower room (floor 0)      | lift (floor 128) | upper ledge (floor 128)
                                  |   tag 4          |
   SR 62 on the lift's face ----> |                  | <---- WR 88 on this edge
```

1. Draw the platform sector against the upper ledge, 64 × 64 or larger. Its floor = the upper floor (128).
2. Tag it (New → 4).
3. The line between the platform and the **lower room** (the face the player sees from below): action **62** (SR Lift), tag 4. The player presses the lift's face to call it down. Its lower texture is the lift's side: `PLAT1` or `SUPPORT2`, with **lower unpegged off** so the pattern rides with the platform.
4. The line between the platform and the **upper ledge**: action **88** (WR Lift, monsters can use it), tag 4. Stepping onto the lift from the top lowers it.
5. Optionally, a switch beside the lift at the bottom with 62 and tag 4.
6. Mark it: a different floor flat (`STEP2`, a metal plate), a light strip.

The lift lowers to the **lowest neighbouring floor**. Every sector that touches the platform counts: keep pits and deeper pools away from it, or put a small border sector between them.

### Static stairs, quickly

1. Draw the staircase area as one rectangle with Ctrl+Shift+D. Before releasing, Shift+wheel to subdivide it into as many sectors as steps (each at least 24 deep).
2. Select the steps **in order** from bottom to top. Set the first step's floor to 16 and the last to the top height in their dialogs.
3. **Ctrl+G** (floor gradient) spreads the heights evenly between them. Check that each step is 24 or less.
4. In visual mode, texture the step faces (lower textures) with `STEP1`–`STEP6`, or the wall texture with lower unpegged. G for light, for example darker at the bottom.

The **Stair Sector Builder** (Mode menu and toolbar) does the same in one dialog, including curved stairs along a line path: select the lines or sectors, start it, set the number of steps, the step height, and textures.

### Stairs that build themselves

1. Draw the steps as a row of sectors at floor level, all with the **same floor flat** (for example `FLAT20`), different from the room's flat around them.
2. Make sure each line between two steps has its **front side on the lower (earlier) step**: in Linedefs mode, check the tick marks and flip with F.
3. Tag only the first step.
4. Put action **7** (S1, step 8) or **127** (S1, turbo, step 16) on a switch, or **8**/**100** on a walk line, with that tag.
5. Texture the step faces in advance: the lines between steps will show lower textures once they rise.

For a staircase that **sinks** into the floor, use **Generalized Actions → Stairs** with direction down.

### A rising bridge

1. Over a pit (floor −128, with lava or slime), draw the bridge as a row of segments across from bank to bank. Floors at −128.
2. Each segment must touch a sector at the target height: split the bridge lengthwise so the side segments touch the banks, or put a thin "post" sector at bank height on the side of each segment.
3. Tag all segments the same. Switch with **18** (S1 Floor raise to next higher floor), or a W1 line with **119**.
4. When the switch is used, every segment rises to its next higher neighbour: the bank.

If one segment stays down, it has no neighbour at bank height (Chapter 12).

### A sinking floor trap

1. A sector in the room (or the whole room floor) tagged.
2. A W1 line around it, or at the room's entrance, with **38** (Floor lower to lowest neighbour).
3. Below the room, a lower area with monsters and a way back up (a lift, stairs). The floor sinks to the lowest neighbouring floor, so the lower area must touch the sinking sector.

### A crusher

1. Draw the crusher's sector in a corridor, ceiling at the top of the stroke.
2. Tag it. A W1 line before it with **6** (fast) or **25** (slow); **73**/**77** for WR versions.
3. Give its side walls a texture that reads as machinery and set them **upper unpegged** so they stay fixed.
4. For a row of crushers out of step, give each a different resting ceiling height.
5. Optionally a stop line with **57** (W1) behind it.

Crushers do not stop for the player; make the rhythm readable so a careful player can pass.

## Part VIII, Chapter 30: Hurt floors, secrets, teleporters, traps and exits {#part-viii-chapter-30-hurt-floors-secrets-teleporters-traps-and-exits}

### A hurt floor: nukage, slime, lava

1. Draw the pool as a sector inside the room. Floor 8 to 16 lower than the room, so the edge is visible and the player can step out (never more than 24 lower if they must climb out).
2. Floor flat: `NUKAGE1` (green), `FWATER1` (water, no damage needed), `SLIME01` (brown), `LAVA1`, `BLOOD1`. The engine animates them.
3. **Special**: 7 (5 damage), 5 (10 damage) or 16 (20 damage); 4 adds a blink to 20 damage.
4. Light: a liquid looks better bright. Use 192 or more, or the Boom light transfer of Chapter 14 to light only the floor.
5. Place a **Radiation shielding suit** (2025) before a long walk through a damaging area.

In a Boom configuration, the **Generalized Effects** tab combines damage with a light effect (a flickering lava pool, glow special 8 plus 20 damage) and with the secret bit.

Rules for fair hurt floors:

- Lava and 20-damage floors are deadly in seconds: keep crossings short, or give a suit.
- A pit with a damaging floor must have a way out: a lift, stairs, a teleporter. Otherwise it is a death trap; that is acceptable only if the player sees it coming.
- Monsters are never hurt by floors, so they happily stand in lava.

### A secret

1. Choose a sector the player will walk into: the floor of a hidden room, the top of a ledge, the inside of a secret closet.
2. **Special 9** (Secret). In Boom, the Generalized Effects secret bit combines it with light or damage.
3. Make the way in: a secret door (Chapter 28), a jump, a lift with a hidden trigger, a switch somewhere visible.
4. Put a reward in it: armour, a soul sphere, a better weapon early, a backpack.

Check the secret count: the end-of-level screen shows the secrets found, and ports such as dsda-doom and Woof! show the count on the automap and announce a secret when you find it.

### A teleporter

1. **Pad**: a small sector (64 × 64) with flat `GATE1`–`GATE4`, light 192 or more, inside the room.
2. **Lines**: all four pad lines get **97** (WR Teleport), with their **front sides facing outward**, away from the pad. A player stepping onto the pad crosses from the front side and teleports. Check the ticks in Linedefs mode; flip with F where needed.
3. **Tag**: New → 5 on all four lines.
4. **Destination**: another sector, tagged 5 (it can be a pad with `GATE` flat too, without lines, so the player does not teleport straight back). Put a **Teleport destination** thing (14) in it, facing the way the player should look.
5. Keep the destination clear: anything standing on it is telefragged.

For a **one-time** teleport use 39 (W1). For teleporting **monsters only** (from a sealed pen into an arena), put **125**/**126** on lines the monsters cross, for example lines around the pen's floor, and a destination in the arena. Boom's **silent teleporters** (207/208, line-to-line 243/244) move the player without flash or sound and keep the view angle: useful for invisible loops and for moving between identical-looking areas.

### A monster closet

1. Build a small room behind a wall, out of view, with monsters in it.
2. Between the closet and the room, build a door slab (Chapter 28), with the face on the room's side textured like the wall. Tag it (say 8). No specials on its faces.
3. Put a **W1** line with **2** (Open door, stays) and tag 8 where the player commits: across the doorway of the room, around the key's pedestal, at the top of a lift.
4. Leave the closet monsters without the ambush flag: once the door opens they hear the next shot and come out.

Variants: a wall that sinks (a sector with its floor raised to its ceiling, W1 **38** lowers it), monsters teleported into the room from a sealed pen (W1 lines in the pen with 126, opened by lowering a wall), and the lights going out (W1 **35** sets the tagged sectors' light to 35; W1 **104** to the darkest neighbour).

### An ambush on a key

1. The key on a small raised pedestal sector.
2. Four W1 lines around it, each with the closet action (2, 38 …) and the closet tag. Whatever side the player walks in from, the trap fires.
3. Give the player room to fight and a way out: the closets should open behind or beside the player, not block the only exit.

### Teleport-in rooms: against door fights

A **door fight** happens when a big room full of monsters is entered through a door: the monsters see the player in the doorway, wake, and the player steps back and kills them one by one through the opening. It is safe for the player and dull, and it wastes the room's design. Players notice it quickly.

**Why the ambush flag does not fix it.** An ambush ("deaf") monster ignores noise, but only as long as it cannot also see the player: when the player fires, every ambush monster with a line of sight to him wakes, wherever it faces (Chapter 9). Turning monsters away from the door lets the player walk in unseen, but the first shot from the doorway still starts a door fight. It also leaves many monsters staring at walls.

**The teleport-in room.** The room starts empty. Its monsters wait in a sealed **pen** outside the map. When the player is inside the room, the pen opens and the monsters teleport onto a few **pads** in the room, a few at a time. Nothing can be shot from the doorway because nothing is there yet.

```
 pen box (conveyor east)          barrier   pad lines        return strip (conveyor east)
 +--------------------------+----------+  126 / 267   +------+------+------+------+------+
 | E1  E2  E3  E4 o o o o ->|  floor   |-> pad A     |  R1  |  R2  |  R3  |  R4  |      |
 | |   |   |   |  o o o   ->|   +32    |-> pad B     |  267 line-to-line back to the    |
 | |   |   |   |  o o o o ->|  W1 38   |-> pad C     |  exit line E1..E4 with its tag   |
 +--------------------------+----------+              +------+------+------+------+------+
   all sectors on one tag P; a 252 control line on tag P pushes everything east;
   a 242 control sector on tag P puts a fake water surface just under the pen ceiling
```

| Part | How it is built | What it does |
| --- | --- | --- |
| Pen box | One sector far outside the map, tag P. The monsters stand in one row per pad | Holds the room's monsters. Sealed: no sound or sight reaches them |
| Conveyor | A small control sector with a Boom 252 line (carry, no scroll) on tag P, 64 long, running east | Pushes everything in the pen, the barrier and the return strip east, about 2 units per tic |
| Barrier | A strip 32 wide east of the pen, floor 32 higher, tag P | Holds the monsters back until the room is entered |
| Triggers | Every line the player can cross into the room: W1 38 (floor lower to lowest neighbour), tag P | Lowers the barrier to the pen's floor |
| Pad lines | The barrier's east edge, split into one line segment per row: 126 (WR monster-only teleport, with fog) to the pad's tag | Sends each monster of a row to that row's pad |
| Pads | A small square sector in the room with the pad tag and a teleport destination thing (type 14) | Where the monsters appear, facing the thing's angle |
| Return strip | Five strips east of the pad lines, tag P, with four return lines R1–R4: **267** (WR silent line-to-line teleport, monsters only), each with its own tag | A monster whose pad is occupied rides on and is sent back to the end of the queue to try again |
| Exit lines | Four free-standing lines E1–E4 across the pen near its west end, each with the tag of one return line, running the opposite way to it, spaced twice the largest monster's radius plus 8 | Where returned monsters come out: at the height they went in, so the rows never compete for one spot |
| Water | A small control sector with a Boom **242** line (transfer heights) on tag P, its floor 1 unit under the pen ceiling | A fake water surface. A Boom conveyor carries floating monsters (cacodemons, lost souls) only under water |

Monsters arrive asleep: a teleport makes no noise that wakes anything. They wake when they see the player or when he fires. A monster cannot teleport onto a spot another thing stands on, so a pad takes the next monster once the previous one has walked off it. In practice: the first few arrive at once, the rest follow in waves as soon as the fight starts.

**Building one in UDB:**

1. **Decide the room.** The sectors whose monsters can see an entrance, plus everything connected to them without a door. Write down every way in: doors, open archways, stairs, lifts, teleporters.
2. **Draw the pen** in empty space well outside the map, so no line of it is near the playable area: the pen box, the barrier strip and five return strips. Same floor and ceiling heights everywhere (for example 0 and 128), the barrier's floor 32. Give pen, barrier and return strips one new tag P.
3. **Draw the conveyor control sector** beside the pen and put special 252, tag P, on one of its lines that runs east, 64 long (Chapter 31). Draw a second small control sector with its floor 1 unit under the pen ceiling (127 for a ceiling of 128) and put special 242, tag P, on one of its lines: the pen is now "under water", and floating monsters ride the conveyor too.
4. **Make the return lines.** The four lines between the return strips get special 267 and a new tag each, R1 to R4, front side facing west. For each, draw an exit line across the pen near its west end, from wall to wall less 4 units at each end, both sides in the pen sector, with the same tag and **running the opposite way** (so the monster keeps moving east). Space the exits twice the largest monster's radius plus 8 apart, the first one that far from the west wall.
5. **Choose the pads**: three to six spots spread over the room where groups of monsters stood, at least about 192 units from every entrance (or monsters appear in the player's face) and clear of walls and ledges for the largest monster that uses them. Draw a 32 × 32 or 64 × 64 square there with the room's floor, ceiling, flats and light (but not the secret special), give it a new pad tag, and put a destination thing in it.
6. **Split the barrier's east edge** into one segment per pad and give each segment special 126 and its pad tag. The segments' front sides must face the pen: teleport lines only work when crossed from the front.
7. **Move the monsters** into the pen, each into the row of the pad it should use, with a gap between them. Keep their skill flags.
8. **Add the triggers.** On every entrance line that has no action yet: W1 38, tag P. Where the entrance is a door face or another action line, draw a free-standing line just inside the room, parallel to it, with both sides in the same sector, and give it W1 38, tag P.
9. **Set two flags on every trigger line**: **pass use action** (Boom, 512), or the use key hits the trigger instead of a door or switch behind it; and on every helper line **not shown on automap** (128).
10. **Test it** (see below).

**Pitfalls:**

- **Floors with an effect tag.** A pad sector gets its own tag, so on ice, mud, a sky-transfer area or a moving floor it would lose that effect in its square. There, use Boom's silent monster-only line teleport **267** instead of 126: the destination is a short free-standing line in the room with the pad tag, and the monster appears on its front side. Boom picks the lowest-numbered line with the tag, so draw the destination line before the pad lines (or check the numbering). Silent means no fog.
- **Retry that jams.** A strip that pushes blocked monsters back west, against the queue, looks like a simpler retry but jams at the teleport line: the monster can never cross again and stays in the pen for good, and 100 % kills become impossible. Keep everything after the pad lines moving east and send failed monsters back by teleport.
- **One return spot per return line.** The obvious return, a 126 line to a destination thing at the pen's west end, fails in practice: the rows reach a return line side by side, only one monster gets the spot, and the others ride on. After the last return line they are pushed against the end wall, asleep, for good. Line-to-line returns (267) put each monster back at its own height, so the rows never compete. Keep return spots away from the walls, too: a monster placed closer to a wall than its radius sticks in it.
- **Floating monsters.** A Boom conveyor carries a thing only if it stands on the floor and has gravity, or if it is under water. An asleep cacodemon or lost soul in a dry pen never moves, and every monster behind it in its row stays stuck. The 242 water control sector fixes it; nothing of it is visible, because nobody ever sees the pen.
- **Barrels and decorations at a pad.** A monster cannot teleport onto a spot another solid thing overlaps. A barrel 38 units from a pad keeps every monster with a radius over 28 (demons, cacodemons, mancubi) out for good. Keep a pad farther from solid things than the largest radius of its row plus theirs.
- **The use key.** Doom's use trace stops at the first line with an action. A trigger 8–16 units in front of a door face makes the door unusable from that side, and every untouched W1 trigger keeps blocking forever, because a W1 line only clears itself. Pass use (512) on all triggers prevents it.
- **Bosses and set pieces.** Leave a boss in its arena, and leave rooms alone whose fights run on a timetable (voodoo-doll scripts, timed crushers or stairs): pads must not sit on moving or sinking floors.
- **Starts and dolls.** If the player start or a voodoo doll lies inside the room, the triggers are never crossed and the monsters never arrive. Check both.
- **Every way in needs a trigger.** A missed entrance means a room that stays empty, and monsters that can never be killed.

**Editing later** is simple: drag a monster into a pen row to add it to that pad, delete it to remove it, drag a pad sector (with its thing) to move the arrival spot. Keep the tags.

**Testing.** Test in a copy of the map from which every monster outside the pens has been removed; otherwise ordinary monsters fight the test player and hide what the pens do. Stand outside an entrance without moving: the room must stay empty. Walk in: the first monsters appear within a second or two. Then test the bad case: trigger the room, leave it at once, wait a minute out of sight, come back and fight. Every monster of the pen must arrive, cacodemons included; check the kill count at the end, and look into the pen with noclip if one is missing. Finally press use on every door and switch near a trigger, from both sides.

**The per-monster variant.** Instead of a few pads, every monster can get its own lane, destination and tag, and appear exactly where it was placed. It keeps the original layout but makes hundreds of tags and lines, and is hard to edit by hand; only worth it with a script that builds it.

### Closets against door fights

Teleport-in rooms are one answer to door fights; **monster closets** are the other, and the classic one: the room starts empty, its monsters wait behind the walls, and the walls open when the player is inside. Nothing waits in view of the doorway, and the room looks as designed once the closets are open. The basic closet is described above (A monster closet); this section is about turning a whole room's monsters into closets.

**Closets or teleports?**

| Choose closets when | Choose teleports when |
| --- | --- |
| The room is an enclosed hall | The area is open sky: yards, canyons, lakes |
| There is empty space behind its walls for the closets | The walls back onto other rooms, or there is room for only a few closets |
| You want the arrival to look built: walls sliding up, shooters stepping onto a gallery | Many monsters must arrive, or the room has many entrances and no good walls |
| You can check the closet faces by eye in the editor | You want to edit arrivals later without touching the room's walls |

**Where a closet fits.** A closet is a door slab 16 deep in the wall plus the closet behind it, 96 deep for small monsters and 128 or more for big ones (a mancubus needs about 104, an arachnotron 136), 128 or 192 wide. The whole space behind the wall must be empty: no other sector, no line within a few units. Then three rules:

- **Away from the entrances**: at least about 192 units from every way in, or the wall opens in the player's face and the fight moves back to the doorway.
- **Nothing in front**: no solid decoration or barrel within about 96 units in front of the closet, or it blocks the way out. Check your lamps, columns and skull poles.
- **Spread out**: closets on different walls, so the fight comes from several sides, and on galleries or ledges where the room has them, so the shooters appear where they stood before.

**Building the closets in UDB:**

1. **Split the wall line** where the closet goes: insert vertices at both ends of the opening. The piece between becomes the door face.
2. **Draw the slab and the closet** behind it: the slab 16 deep with floor = ceiling = the room's floor; the closet as deep as needed with the room's floor and a ceiling 128 above it (or the room's ceiling, if that is lower). The face line now has the room on its front and the slab on its back.
3. **Texture the face** with the wall's texture in the **upper** slot, so it reads as wall while closed and the texture rides up with the door. To continue the wall's pattern exactly:
   - **x offset**: the wall's x offset plus the distance from the start of the original wall line to the face's start (UDB's auto-align does the same along a run).
   - **y offset**: if the wall is drawn from the ceiling (no lower unpegged flag), use (room ceiling − (room floor + texture height) + wall's y offset), reduced modulo the texture height; if the wall has lower unpegged, use the wall's own y offset.
4. **Flags**: on the face, **secret** (the automap draws a plain wall); on the slab's side lines (the door tracks) **lower unpegged**; on all closet lines **not shown on automap**.
5. **Tag** all slabs of the room with one tag T. A slab opens to the lowest neighbouring ceiling minus 4, which is the closet's ceiling.
6. **Fill the closets**: the biggest monsters first, into closets deep enough; shooters into closets that open onto galleries and ledges, melee monsters onto the floor. Keep every monster's skill flags, face them into the room, and leave them without the ambush flag so they come out at the first shot.
7. **Triggers**: every entrance gets a W1 line with **2** (open door, stays) and tag T; where the entrance line already has an action, draw a free-standing line just inside. Give every trigger **pass use** (Chapter 30, teleport-in rooms: the use key).
8. **Rebuild nodes** and check the faces in the editor's 3D view: the closed closets should be invisible, unless you want a hint.

**Pitfalls:**

- **Monsters that do not fit stay in the room.** That is fine for a few small ones (a short fight at the door is normal Doom), but count them.
- **Low rooms**: a closet cannot be taller than the room. In a room under 128 high, the closet gets the room's ceiling, and tall monsters (64 units: knights, barons, mancubi) need at least 68.
- **Opening by sound**: closet monsters hear nothing while their door is shut. Once open, they wake at the player's first shot or when they see him.
- **Existing traps**: do not put closets in walls that already open (secret doors, existing closets, lowering walls), and check that the new triggers do not sit on lines that already have an action.

**Testing** works as for teleport-in rooms: stand in the doorway without moving (the room must stay empty and the walls closed), walk in (the walls open and the monsters come out), press use on every door and switch near a trigger, and run a check for monsters stuck in walls or in each other inside the closets.

### Exits

| You want | Build |
| --- | --- |
| Exit switch | A recess with an exit switch texture, back line special **11** (S1) |
| Exit by walking | A W1 line with **52** across a doorway or around a pad |
| Secret exit | **51** (S1) or **124** (W1) |
| Exit by shooting | Boom **197** (G1) |

Doom II rules: MAP15's secret exit goes to MAP31, MAP31's to MAP32, both back to MAP16; MAP30's exit ends the game. UMAPINFO changes all of this (Chapter 33). Mark exits: `EXITSIGN` over the door, a distinctive room.

## Part VIII, Chapter 31: Boom features step by step {#part-viii-chapter-31-boom-features-step-by-step}

All recipes here need the **Boom** (or MBF21) game configuration in UDB and a Boom-family port at complevel 9 or higher for testing.

### Control sectors

Most Boom effects are set up by a line that is never seen: it sits in a **control sector**, a small sealed sector outside the playable map. Draw a rectangle in empty space (64 × 128 or so). Its lines are one-sided walls facing inward; the effect lines are some of them.

Two facts you will use again and again:

- **Length and direction of the line** carry the speed and direction of scrollers, conveyors, wind and currents. The direction is from the line's first vertex to its second. A rectangle's opposite walls run in opposite directions, so if the effect goes the wrong way, use the opposite wall of the control sector. Do not flip a one-sided line: its front would face the void.
- **The control sector's own floor, ceiling and light** carry the values for deep water, light transfers and similar effects.

Use one control sector per effect and give each effect a new tag.

### A conveyor belt or a river with a current

1. Draw the belt as a sector (or several), tag it (say 20). Floor flat with a pattern so the motion shows.
2. Control sector: a rectangle whose long wall points the way the belt should run. Make the wall 32 long for about 1 unit per tic, 64 for 2 … (Chapter 15). For a long wall, put a vertex on it to cut the effect line to the length you want.
3. That control line: action **253** (Scroll floor and carry things), tag 20.

Use **252** to carry without scrolling the flat, **251** to scroll the flat without carrying (a lava river that only looks like it flows), **250** for ceilings.

### A waterfall

1. A wall with a waterfall texture: Doom II's `BFALL1` (blood) and `SFALL1` (slime) are already animated; for water, use a custom texture with vertical streaks (Chapter 32).
2. On that wall's line: action **255** (Scroll by offsets). The sidedef's offsets become the speed per tic: y offset −2 scrolls the texture down at 2 units per tic.
3. Put a pool with `FWATER1` at its foot and a little light.

For a horizontal scroll (a monitor text, a moving belt seen from the side) use **48** (left) or **85** (right), or 255 with an x offset.

### Ice and mud

1. The floor sector, tagged (say 21). In the sector dialog's **Generalized Effects**, tick **friction** (bit 256), combined with any light effect you want.
2. Control line: action **223** (Friction), tag 21. **Length** sets the friction: longer than 100 makes ice (try 160), shorter than 100 makes mud (try 48).
3. Ice flat (`FLAT10` looks pale enough, or a custom ice flat) and a little more light.

### Wind and currents

1. Tag the area (say 22), tick the **push/pull** bit (512) in its generalized effect.
2. Control line **224** (wind, pushes everything) or **225** (current, only things on the floor), tag 22, pointing the way it should push. Length sets the strength.

For a **whirlpool** or a **vent**, put a **Point puller** (5002) or **Point pusher** (5001) thing in the tagged area and a control line **226** with the tag; its length sets the strength.

### Deep water

1. **The pool sector**: its real floor deep below the surface, for example −128, ceiling as the room. Floor flat: the water surface (`FWATER1`). Tag it (say 23). Make sure the player can climb out of it at the real floor level (steps of 24 or a lift): they walk on the bottom.
2. **The control sector**: floor height = the water surface (0), ceiling = the room's ceiling. Its floor and ceiling flats are what the player sees of the surface from below.
3. **The control line**: action **242**, tag 23. Its texture slots name colormaps: put `WATERMAP` (a tinted colormap made in SLADE, Chapter 20) in the **lower** slot for the underwater view. Leave the middle and upper slots at `-` for a normal view above water.
4. UDB does not know colormap names and reports them as unknown textures in map analysis. That warning is expected on 242 lines.

The same line with only a colormap in the **middle** slot and a control floor below the real floor tints a whole area without water: fog, red light, a haze.

### A second sky

1. Make or pick the sky texture (Chapter 32).
2. Control line: action **271** (Transfer sky), its **upper texture** = the sky texture name, tag 24.
3. Every sky sector (ceiling `F_SKY1`) that should show this sky gets tag 24. Untagged sky sectors keep the map's default sky.

272 does the same, mirrored.

### Glass and force fields

1. A line between two sectors with a middle texture (a fence, a custom glass texture, `MIDSPACE` style grids).
2. Action **260** (Translucent), tag 0: this line's middle texture becomes 50 % see-through. With a tag, every line with that tag becomes translucent.
3. Make the line **impassable**. Remember that shots pass through (Chapter 14).

### Light only on the floor (or ceiling)

1. A glowing pool under a dark ceiling: tag the pool (25).
2. Control sector with the light level the floor should have (for example 224).
3. Control line **213** (floor light) with tag 25. **261** does the same for the ceiling.

### An elevator

1. The elevator car: a sector with floor and ceiling both moving. Floor at the lower stop, ceiling 128 above.
2. Every stop is a sector **next to** the car with its floor at a stop height (the landings).
3. Inside the car: a switch with **230** (SR, elevator up to next higher floor) and one with **234** (SR, down to next lower floor), tag = the car.
4. On each landing, a call switch **238** (SR, to the floor of the switch's own sector), tag = the car.

### Generalized actions in practice

Any combination the fixed list lacks is one dialog away: right-click the line, open the action browser, **Generalized Actions**.

| Example | Category and options |
| --- | --- |
| A door that opens fast, waits 9 s, closes, monsters may use it | Door: trigger DR or SR, speed fast, kind open-wait-close, delay 9 s, monsters yes |
| A door that needs all three keys | Locked Door: lock "all 3 keys" |
| A floor that sinks and turns into the lava next to it | Floor: direction down, target lowest neighbour floor, change "copy texture and special", model numeric (the neighbour it moves to) |
| A silent slow crusher | Crusher: speed slow, silent yes |
| A stair that sinks into the floor | Stairs: direction down, step size 8 or 16 |

The resulting number appears in the action field; the comment in UDB's info panel describes it in words.

## Part VIII, Chapter 32: Custom textures, flats, skies and animations {#part-viii-chapter-32-custom-textures-flats-skies-and-animations}

This chapter goes from an image file to a texture in the map. You keep a **resource WAD** (say `myres.wad`) next to the map WAD, edit it in SLADE and load it in UDB as a resource.

### The project setup

1. SLADE: **File → New Archive → WAD**, save it as `myres.wad`.
2. Add empty marker entries: `P_START`, `P_END`, `FF_START`, `FF_END` (and later `C_START`, `C_END` if you need colormaps).
3. **Archive → Texture Editor**, **Import from Base Resource Archive** (Chapter 20). Save.
4. UDB: **Edit → Map Options** (F2), add `myres.wad` to the resources below the IWAD. UDB reloads; your textures appear in the browser.

After each change in SLADE, save there and press **F8** in UDB (Reload resources) to see it.

### A wall texture from a picture

1. SLADE: import `brickwall.png` (128 × 128) between `P_START` and `P_END`, rename it to `MYBRICK1`, **Convert to… → Doom Gfx**.
2. Right-click → **Add to TEXTUREx**. A texture `MYBRICK1`, 128 × 128, is created.
3. Save; F8 in UDB; apply `MYBRICK1` in visual mode.

### A variant without new art

1. In SLADE's Texture Editor, select `MYBRICK1`, copy and paste it, rename the copy `MYBRICK2`.
2. Add a second patch on top: an IWAD patch (a pipe, a light, a crack) at the position you want.
3. Or make a coloured variant of the patch first: duplicate the patch entry, **Colour Remap** a range of browns to reds, add it to `PNAMES` and use it in the new texture.

### A flat

1. Import a 64 × 64 PNG between `FF_START` and `FF_END`, name it `MYFLOOR1`, **Convert to… → Doom Flat**.
2. Save, F8, apply it to a floor in visual mode.

### A switch texture

1. Make two textures of the same size: `SW1MYSW` (off) and `SW2MYSW` (on). The SW1/SW2 prefix is only convention; the `SWITCHES` lump defines the pair.
2. Add a `SWITCHES` lump that lists all stock pairs and your new one (Chapter 21): take `SWITCHES` from a Boom-compatible resource, **Convert to SWANTBLS**, add `3 SW1MYSW SW2MYSW` under `[SWITCHES]`, **Compile to SWITCHES and ANIMATED**.
3. Use `SW1MYSW` on a switch line. In the game it flips when used.

### An animated texture or flat

1. Make the frames as consecutive textures (`MYFALL1` … `MYFALL4`, defined in that order in `TEXTURE1`) or as consecutive flats between the markers (`MYLAVA1` … `MYLAVA4`, in that entry order).
2. Write `SWANTBLS` with all the stock animations plus yours, and compile it. The stock list for Doom II, as in the engine:

```
[FLATS]
8 NUKAGE3  NUKAGE1
8 FWATER4  FWATER1
8 SWATER4  SWATER1
8 LAVA4    LAVA1
8 BLOOD3   BLOOD1
8 RROCK08  RROCK05
8 SLIME04  SLIME01
8 SLIME08  SLIME05
8 SLIME12  SLIME09
8 MYLAVA4  MYLAVA1
[TEXTURES]
8 BLODGR4  BLODGR1
8 SLADRIP3 SLADRIP1
8 BLODRIP4 BLODRIP1
8 FIREWALL FIREWALA
8 GSTFONT3 GSTFONT1
8 FIRELAVA FIRELAV3
8 FIREMAG3 FIREMAG1
8 FIREBLU2 FIREBLU1
8 ROCKRED3 ROCKRED1
8 BFALL4   BFALL1
8 SFALL4   SFALL1
8 WFALL4   WFALL1
8 DBRAIN4  DBRAIN1
8 MYFALL4  MYFALL1
```

Entries whose textures do not exist (such as `SWATER` in Doom II) are skipped by the engine. The speed is in tics per frame: 8 is the stock speed, smaller is faster.

3. Apply the **first** frame in the map; the engine cycles the rest.

### A custom sky

1. Paint a sky 256 wide and 128 tall (Doom II's size). It repeats four times around the horizon, so its left and right edges must match. Taller skies are drawn by modern ports.
2. Import it as a patch, convert to Doom Gfx, and either make a texture named `SKY1` (replacing the default sky of MAP01–11; `SKY2` and `SKY3` cover the other Doom II episodes) or give it its own name, such as `MYSKY`.
3. With its own name, assign it per map with `skytexture = "MYSKY"` in UMAPINFO (Chapter 33), or to some areas only with a 271 sky transfer (Chapter 31).

### Using a texture pack

Packs such as OTEX or the Community Chest textures ship as WADs with their own `TEXTURE1`, `PNAMES`, `ANIMATED` and `SWITCHES`. Load the pack as a resource in UDB and map with it. At release time, either ship the pack alongside (if its licence allows and players should load it), or copy only the textures you used into your WAD (Chapter 35).

## Part VIII, Chapter 33: Level info and music {#part-viii-chapter-33-level-info-and-music}

### UMAPINFO

A `UMAPINFO` lump in your WAD sets per-map information for all ports that support it (dsda-doom, Woof!, PrBoom+, Eternity, GZDoom and others). Create it in SLADE (**New Entry**, name `UMAPINFO`) and write one block per map:

```
MAP MAP01
{
  levelname = "The Intake"
  label = "MAP01"
  author = "Your Name"
  music = "D_MYSONG"
  skytexture = "MYSKY"
  next = "MAP02"
  partime = 180
}

MAP MAP15
{
  levelname = "Night Game"
  nextsecret = "MAP31"
}

MAP MAP07
{
  levelname = "The Pit"
  bossaction = Fatso, 23, 666
  bossaction = Arachnotron, 30, 667
}

MAP MAP30
{
  levelname = "The End"
  intertext = "You did it.", "The last gate is closed."
  interbackdrop = "FLOOR7_2"
  endgame = true
}
```

| Key | What it sets |
| --- | --- |
| `levelname` | The name on the automap and the intermission screen |
| `label` | The prefix before the name on the automap (`MAP01`); `label = clear` removes it |
| `author` | The author, shown by ports that display it |
| `music` | The music lump (`D_…`) for this map |
| `skytexture` | The sky texture for this map |
| `next`, `nextsecret` | The map after the normal and the secret exit |
| `partime` | Par time in seconds |
| `levelpic`, `enterpic`, `exitpic` | Graphics for the name and the intermission background |
| `intertext`, `intertextsecret` | Text screen after this map (normal / secret exit), one string per line; `intertext = clear` removes a default text |
| `interbackdrop`, `intermusic` | Flat or graphic and music behind that text |
| `endgame`, `endpic`, `endbunny`, `endcast` | End the game after this map, with a picture, the bunny scroller or the cast call |
| `nointermission` | Skip the tally screen after this map |
| `episode` | Adds an entry to the episode menu (start map, name, key) |
| `bossaction` | When all monsters of a type die, run a linedef action on a tag: `bossaction = Cyberdemon, 23, 10`. `bossaction = clear` removes the default MAP07 rules |

The monster names in `bossaction` are the ZDoom class names (`Fatso`, `Arachnotron`, `Cyberdemon`, `SpiderMastermind`, `BaronOfHell` …). The action is any linedef special number, the tag any sector tag. This is how you make a door open when the boss dies on any map.

Test UMAPINFO changes with Run Archive in SLADE or with UDB's test (the map WAD and resource WAD are loaded together). A typo in UMAPINFO is usually reported in the port's console or log.

### Without UMAPINFO

For vanilla and Chocolate Doom, the map name comes from the intermission graphics `CWILV00`… (Doom II) and the automap text built into the executable; DEHACKED can change the automap names. Next maps, secret exits and bosses follow the fixed Doom II rules (Chapter 16).

### Music for a map

1. A MIDI file, imported in SLADE and named `D_MYSONG` (Chapter 21).
2. In `UMAPINFO`, `music = "D_MYSONG"` in the map's block.
3. Or, without UMAPINFO, name it after the stock lump of that map (`D_RUNNIN` for MAP01) to replace it.

Set `intermusic` for the text screens and replace `D_DM2TTL` (title), `D_DM2INT` (intermission) and `D_READ_M` (text screen) for a complete soundtrack.

## Part IX, Chapter 34: Balancing ammo, health and armour {#part-ix-chapter-34-balancing-ammo-health-and-armour}

A map is balanced when a player of the intended skill can finish it from a **pistol start** (100 health, no armour, a pistol with 50 bullets) without running dry, while still feeling the pressure. You get there with a little arithmetic, then playtesting.

### The numbers

**Ammo per pickup** (skills 2–4; on skill 1, I'm Too Young To Die, and skill 5, Nightmare, every ammo pickup gives double):

| Pickup | Type | Amount |
| --- | --- | --- |
| Clip | 2007 | 10 bullets (5 when dropped by a zombieman) |
| Box of bullets | 2048 | 50 bullets |
| Shells | 2008 | 4 shells |
| Box of shells | 2049 | 20 shells |
| Rocket | 2010 | 1 rocket |
| Box of rockets | 2046 | 5 rockets |
| Cell | 2047 | 20 cells |
| Cell pack | 17 | 100 cells |
| Backpack | 8 | 10 bullets, 4 shells, 1 rocket, 20 cells, and doubles the maximum |
| Shotgun / Super shotgun | 2001 / 82 | 8 shells (a shotgun dropped by a shotgun guy: 4) |
| Chaingun | 2002 | 20 bullets (dropped by a chaingunner: 10) |
| Rocket launcher | 2003 | 2 rockets |
| Plasma gun / BFG9000 | 2004 / 2006 | 40 cells |

**Carrying limits**: 200 bullets, 50 shells, 50 rockets, 300 cells; twice that with a backpack. Ammo above the limit is lost, so do not put a box of shells next to a player who is already full.

**Average damage per unit of ammo**, if everything hits:

| Weapon | Ammo per shot | Damage per shot | Per unit of ammo |
| --- | --- | --- | --- |
| Pistol, chaingun | 1 bullet | 5–15, average 10 | 10 |
| Shotgun | 1 shell | 7 pellets × 5–15, average 70 | 70 |
| Super shotgun | 2 shells | 20 pellets × 5–15, average 200 | 100 |
| Rocket launcher | 1 rocket | 20–160 direct (average 90) plus up to 128 splash | about 150 on a direct hit |
| Plasma gun | 1 cell | 5–40, average 22.5 | 22.5 |
| BFG9000 | 40 cells | 100–800 ball plus 40 tracers of 15–120 | several hundred per target in the spray |
| Fist / chainsaw | — | 2–20; berserk fist ×10 | — |

**Health and armour:**

| Item | Type | Effect |
| --- | --- | --- |
| Health bonus | 2014 | +1, up to 200 |
| Stimpack | 2011 | +10, up to 100 |
| Medikit | 2012 | +25, up to 100 |
| Soul sphere | 2013 | +100, up to 200 |
| Megasphere | 83 | 200 health and 200 armour (blue) |
| Berserk | 2023 | Health to 100, fist ×10 until the map ends |
| Armour bonus | 2015 | +1 armour, up to 200 |
| Green armour | 2018 | 100 armour; absorbs 1/3 of damage |
| Blue armour | 2019 | 200 armour; absorbs 1/2 of damage |

On skill 1, the player also takes half damage.

**What monsters deal per attack** (to judge how much health a fight costs):

| Monster | Attack | Damage |
| --- | --- | --- |
| Zombieman | Bullet | 3–15 |
| Shotgun guy | 3 pellets | 3–15 each |
| Chaingunner | Bullets, rapid | 3–15 each |
| Imp | Fireball / scratch | 3–24 |
| Demon, spectre | Bite | 4–40 |
| Lost soul | Charge | 3–24 |
| Cacodemon | Ball / bite | 5–40 / 10–60 |
| Hell knight, baron | Ball / claw | 8–64 / 10–80 |
| Arachnotron | Plasma | 5–40 |
| Mancubus | 6 fireballs per volley | 8–64 each |
| Revenant | Missile / punch | 10–80 / 6–60 |
| Arch-vile | Fire blast | 20 plus up to 70 blast, throws the player up |
| Cyberdemon | Rocket | 20–160 plus up to 128 splash |
| Spider Mastermind | Bullets, rapid | 3–15 per pellet, 3 pellets per shot |

### Ammo: a calculation per fight

1. Walk the route of the map in the order the player plays it. Split it into **fights**: a room, an ambush, a closet, a boss.
2. For each fight, add up the monsters' **health** (appendix). Example: 6 imps (360), 4 shotgun guys (120), 2 demons (300) = 780.
3. Decide which weapon the player will use there: the best one they have by then.
4. **Ammo needed = health ÷ (damage per unit × hit rate)**. Players miss, shotgun pellets spread at range, and splash is uneven: use a hit rate of about 0.6 for bullets and shotguns, 0.7 for rockets and plasma. For the example with a shotgun: 780 ÷ (70 × 0.6) ≈ 19 shells.
5. Put that much ammo **before or during** the fight, plus a margin of 20–50 % on the skill you balance for. The example needs 19–28 shells: a box of shells and a few loose shells, or the shells dropped by the shotgun guys (4 each, 16 in total) plus one box.
6. Carry the running total: what a player has left after one fight is what they bring to the next. A map balanced fight by fight with a modest margin ends with a modest surplus.

Infighting, barrels, and crushers save ammo; do not count on them, but enjoy them as a bonus. Monsters that drop weapons or clips (zombiemen, shotgun guys, chaingunners) give ammo back: count it.

### Health and armour

- Estimate the damage a fight costs from what the monsters can do while the player kills them: hitscanners at range always hit some, projectiles can be dodged, melee monsters hurt only up close. A rough rule from playtesting: a moderate fight on Hurt Me Plenty costs 20–50 health.
- Place health **after** fights (the player needs it then) and armour **before** hard fights (it only helps if worn).
- Give armour from mid-map on in long maps: green early, blue before the climax.
- Stimpacks fill small gaps, medikits big ones. Do not overfill: health at 100 makes the next medikit worthless.
- A soul sphere or megasphere is the classic secret reward; the map must be finishable without it.

### Difficulty with skill flags

Balance each skill separately: the same map with different thing flags (Chapter 7).

| Skill | Monsters | Items |
| --- | --- | --- |
| 1–2 (Easy flag) | The core set | More health and ammo; ammo doubles on skill 1 anyway |
| 3 (Medium flag) | Core plus extra | The balanced amount |
| 4–5 (Hard flag) | All, including the toughest | Slightly less, or the same with more monsters |

In UDB, select a group of things and set their flags at once; use the **Things filter** (by flags) to view only what one skill sees and check it. A common pattern is to put a heavy monster only on Hard and replace it by two lighter ones on Easy and Medium.

### Testing the balance

- **Pistol start** every map on each skill. Use `-skill 3 -warp 1` (or UDB's test) and play without cheats.
- **Continuous play**: in a set of maps, also play from the first map onward with the inventory carried over; later maps should not become trivial.
- **Watch the end**: if you finish with full ammo of every type and full health, there is too much; if you were punching the last imps, too little.
- **dsda-doom and Woof!** show kills, items, secrets and time on the automap and the intermission. **Record a demo** (`-record name`) of a normal run, and watch it to see where health dropped.
- **Ask other players**, especially less skilled ones. Mappers know where every item is; first-time players do not.

## Part IX, Chapter 35: Packaging and release {#part-ix-chapter-35-packaging-and-release}

### One WAD or two

While working you have the map WAD (from UDB) and the resource WAD (from SLADE). For release, combine them into one file, or ship both with clear instructions. One file is easier for players.

1. In SLADE, open both. In the resource WAD, select the resource lumps (markers with their contents, `PNAMES`, `TEXTURE1`, `ANIMATED`, `SWITCHES`, `UMAPINFO`, music, sounds, colormaps) and copy them.
2. Paste them into the map WAD, or into a new release WAD into which you also paste the maps (each map marker with all its lumps).
3. **Archive → Maintenance**: Remove Unused Patches, Textures and Flats (with all maps present), Remove Entries Duplicated from IWAD, Check Duplicate Entry Names.
4. Add a `COMPLVL` text lump containing `boom` (or `mbf21`, `mbf`, `vanilla`). dsda-doom and Woof! then pick the right compatibility level automatically, so players do not need `-complevel` on the command line.
5. Save under the release name, e.g. `mymap.wad`, 8 characters or fewer for the widest compatibility.

If you used a texture pack, keep its licence: credit it, and check whether it allows copying textures into your WAD (most community packs do, with credit).

### Final test

Copy the release WAD into an empty folder and start it with only the IWAD:

```
dsda-doom -iwad DOOM2.WAD -file mymap.wad -skill 3
```

Play every map from a pistol start in the port you target, and start each map once in a second Boom-family port (Woof! if you used dsda-doom, or the other way round). Look for missing textures (smears, or the port's warning), wrong music, wrong names on the automap, and secret exits that lead to the right map.

### The text file

Releases come with a text file of the same name (`mymap.txt`). The idgames archive uses a template; its main fields:

```
Title                   : My Map
Filename                : mymap.wad
Release date            : 2026-12-13
Author                  : Your name
Description             : One or two sentences about the map.
Additional Credits to   : Texture pack and music authors, testers

* Play Information *
Game                    : Doom 2
Map #                   : MAP01
Single Player           : Designed for
Cooperative 2-4 Player  : Player starts only / No
Deathmatch 2-4 Player   : No
Difficulty Settings     : Yes
New Sounds              : No
New Music               : Yes
New Graphics            : Yes
Demos Replaced          : None

* Construction *
Base                    : New from scratch
Build Time              : Two weeks
Editor(s) used          : Ultimate Doom Builder, SLADE
Known Bugs              : None
May Not Run With        : Vanilla Doom (needs a Boom-compatible port)
Tested With             : dsda-doom, Woof! (complevel 9)

* Copyright / Permissions *
Authors may use the contents of this file as a base for modification or reuse, provided credit is given.
```

State the **target port and complevel** clearly: most "this map is broken" reports come from players running a Boom map in a vanilla port, or a GZDoom map in dsda-doom.

### Publishing

- **idgames** (the Doom community's file archive, mirrored worldwide): upload the WAD and text file in a ZIP. It is permanent; upload a finished version.
- **Doomworld forums**, "WAD Releases & Development": a thread with screenshots, the target port and a download link. Players will report bugs there; fix them and upload a new version.
- Keep a version number in the file and the text, and a short changelog.

## Appendix: quick reference {#appendix-quick-reference}

### Key numbers

| Quantity | Value |
| --- | --- |
| Player height / radius | 56 / 16 |
| Smallest passage for the player | 32 wide, 56 high |
| Highest step a player or monster can climb | 24 |
| Use range | 64 |
| Door opens to | lowest neighbouring ceiling − 4 |
| Door wait (1, 26–28, 117) | 150 tics (about 4 s) |
| Lift wait | 105 tics (3 s) |
| Speeds (units per tic) | slow 1, normal 2, fast 4, turbo 8 |
| Game speed | 35 tics per second |
| Light levels | 0–255, 16 visible steps |
| Flat size | 64 × 64, aligned to a 64-unit world grid |
| Blockmap cell | 128 × 128 |
| Map coordinates | −32768 to 32767; keep within about ±16000 |

### Common linedef specials

| # | Trigger | Effect |
| --- | --- | --- |
| 1 | DR | Door open, wait, close (monsters too) |
| 2 | W1 | Tagged door open, stay |
| 3 | W1 | Tagged door close |
| 4 | W1 | Tagged door open, wait, close |
| 5 | W1 | Floor up to lowest neighbour ceiling |
| 6 | W1 | Fast crusher |
| 7 / 8 | S1 / W1 | Build stairs, step 8 |
| 9 | S1 | Donut: lower a pillar, raise the ring around it |
| 10 | W1 | Lift down, wait, up |
| 11 | S1 | Exit |
| 12 / 13 / 35 / 104 | W1 | Light to brightest neighbour / 255 / 35 / darkest neighbour |
| 16 | W1 | Door close, wait 30 s, open |
| 18 | S1 | Floor up to next higher floor |
| 19 | W1 | Floor down to highest neighbour floor |
| 23 | S1 | Floor down to lowest neighbour floor |
| 25 | W1 | Slow crusher |
| 26 / 27 / 28 | DR | Blue / yellow / red key door |
| 31 | D1 | Door open, stay |
| 32 / 34 / 33 | D1 | Blue / yellow / red key door, stay open |
| 36 | W1 | Floor down fast to highest neighbour floor + 8 |
| 37 | W1 | Floor down to lowest, copy flat and special |
| 38 | W1 | Floor down to lowest neighbour floor |
| 39 / 97 | W1 / WR | Teleport (monsters too) |
| 40 / 44 | W1 | Ceiling up to highest / ceiling down to floor + 8 |
| 41 | S1 | Ceiling down to floor |
| 46 | GR | Tagged door open, stay, when shot |
| 48 | – | Scroll wall texture left |
| 51 / 124 | S1 / W1 | Secret exit |
| 52 | W1 | Exit |
| 53 / 87 | W1 / WR | Perpetual platform start |
| 54 / 89 | W1 / WR | Perpetual platform stop |
| 57 / 74 | W1 / WR | Stop crusher |
| 62 | SR | Lift down, wait, up |
| 88 | WR | Lift down, wait, up (monsters too) |
| 100 / 127 | W1 / S1 | Build stairs turbo, step 16 |
| 102 | S1 | Floor down to highest neighbour floor |
| 103 | S1 | Tagged door open, stay |
| 117 / 118 | DR / D1 | Blazing door open-wait-close / open-stay |
| 119 | W1 | Floor up to next higher floor |
| 125 / 126 | W1 / WR | Teleport, monsters only |
| 140 | S1 | Floor up 512 |
| 141 | W1 | Silent crusher |

Boom additions most used: 213/261 light transfer, 223 friction, 224/225/226 wind/current/point push, 227–238 elevators, 242 deep water, 243/244 line teleport, 250–255 scrollers and conveyors, 256–259 repeatable stairs, 260 translucency, 271/272 sky transfer, and the generalized ranges 0x2F80–0x7FFF (Chapter 10).

### Sector specials

| # | Effect |
| --- | --- |
| 1 / 2 / 3 / 8 / 12 / 13 / 17 | Light: random blink / 0.5 s / 1 s / glow / sync 1 s / sync 0.5 s / flicker |
| 4 | 20 damage + blink |
| 5 / 7 / 16 | 10 / 5 / 20 damage |
| 9 | Secret |
| 10 / 14 | Door-like ceiling: close after 30 s / open after 5 min |
| 11 | 20 damage, exit when health < 11 |
| Boom bits | 32 / 64 / 96 damage 5 / 10 / 20; 128 secret; 256 friction; 512 push/pull |

### Monsters

| # | Monster | Health |
| --- | --- | --- |
| 3004 | Zombieman | 20 |
| 9 | Shotgun guy | 30 |
| 65 | Chaingunner | 70 |
| 3001 | Imp | 60 |
| 3002 / 58 | Demon / Spectre | 150 |
| 3006 | Lost soul | 100 |
| 3005 | Cacodemon | 400 |
| 71 | Pain elemental | 400 |
| 66 | Revenant | 300 |
| 64 | Arch-vile | 700 |
| 69 | Hell knight | 500 |
| 3003 | Baron of Hell | 1000 |
| 67 | Mancubus | 600 |
| 68 | Arachnotron | 500 |
| 16 | Cyberdemon | 4000 |
| 7 | Spider Mastermind | 3000 |
| 88 / 89 / 87 | Icon of Sin brain / spawner / spawn target (MAP30 boss) | – |

### Decorations

| # | Thing | Solid |
| --- | --- | --- |
| 2035 | Exploding barrel | yes |
| 2028 | Floor lamp | yes |
| 85 / 86 | Tall / short tech lamp | yes |
| 34 / 35 | Candle / candelabra | no / yes |
| 44 / 45 / 46 | Tall blue / green / red torch | yes |
| 55 / 56 / 57 | Short blue / green / red torch | yes |
| 70 | Burning barrel | yes |
| 43 / 54 | Burnt tree / big brown tree | yes |
| 48 | Tall techno column | yes |
| 30 / 31 / 32 / 33 | Green / red pillars (tall, short) | yes |
| 25 / 26 | Impaled human / twitching impaled | yes |
| 27 / 28 / 29 | Skull on a pole / heads on a stick / pile of skulls and candles | yes |
| 59–63 | Hanging bodies (not blocking) | no |
| 15 / 18 / 19 / 20 / 21 | Dead player / zombie / shotgun guy / imp / demon | no |
| 24 | Pool of blood and flesh | no |

### Ultimate Doom Builder default keys

| Key | Action |
| --- | --- |
| V / L / S / T | Vertices / Linedefs / Sectors / Things mode |
| W | Visual (3D) mode on and off |
| Insert, Ctrl+D | Start drawing lines (in 2D); insert a thing (Things and visual mode) |
| Ctrl+Shift+D / Shift+Alt+D / Ctrl+Alt+D | Draw rectangle / ellipse / curve |
| Right-click | Properties of the highlighted or selected elements |
| C | Clear selection |
| E | Edit selection: move, rotate, scale, flip |
| F / Shift+F | Flip linedefs / flip sidedefs |
| J / Shift+J | Join / merge sectors |
| M | Make sector mode |
| Shift+D | Make door |
| G / Ctrl+G / Shift+G | Gradient of brightness / floor heights / ceiling heights |
| Ctrl+Shift+C / Ctrl+Alt+V | Copy / paste properties |
| `[` / `]` | Grid smaller / larger |
| H / I | Highlight / event lines on and off |
| F2 / F5 / F6 | Map options / preferences / game configurations |
| F3 / F4 | Find and replace / map analysis |
| F8 | Reload resources |
| F9 / Ctrl+F9 | Test map / test from current position |
| Visual mode: E S D F | Move (forward, left, back, right) |
| Visual mode: wheel, Shift+wheel, Ctrl+wheel | Height ±8, height ±1, light ±8 |
| Visual mode: A / Shift+A / Ctrl+A | Auto-align x / y / both |
| Visual mode: L / U | Toggle lower / upper unpegged |
| Visual mode: Ctrl+C, middle-click, Shift+middle-click | Copy texture, paste texture, flood-fill paste |
| Visual mode: Ctrl+right-click | Texture browser |

## Further reading {#further-reading}

The numbers and rules in this book were checked against the first three sources below. Where documentation and engine disagree (the timings of sector types 12 and 13, for example), the engine code wins, because it is what actually runs.

### Primary sources

- **The Doom source code** (id Software, released 1997; `linuxdoom-1.10` in the `id-Software/DOOM` repository on GitHub). The final word on vanilla behaviour: `p_spec.c` (sector and line specials), `p_map.c` (movement, use, telefrags), `r_segs.c` (texture pegging), `p_floor.c`, `p_doors.c`, `p_plats.c` and `p_ceilng.c` (moving sectors).
- **Boom reference** (`boomref.txt`, TeamTNT, 1998). Every Boom linedef and sector type, the generalized bit layouts, scrollers, friction, pushers, deep water and translucency. A copy ships in the `docs` folder of the Woof! source port.
- **dsda-doom source code** (`dsda-org/dsda-doom` on GitHub). A maintained descendant of Boom and PrBoom+, useful to see how Boom, MBF and MBF21 features behave today.

### Specifications

- **The Unofficial Doom Specs** by Matthew S. Fell (1994): the classic description of the WAD format, map lumps and thing, linedef and sector types.
- **UMAPINFO specification** (published on Doomworld, with a reference implementation in the PrBoom+ and dsda-doom sources): map names, music, next maps, intermission texts and boss actions.
- **MBF21 specification** (`kraflab/mbf21` on GitHub): the MBF21 line and thing flags and the DEHACKED extensions.

### Wikis and books

- **Doom Wiki** (doomwiki.org): an article for nearly every lump, linedef type, sector type, thing, engine bug and limit, with links to the code.
- **ZDoom Wiki** (zdoom.org/wiki): mainly about ZDoom features, but with clear explanations of the classic map format, UDMF and ACS.
- **Game Engine Black Book: DOOM** by Fabien Sanglard (2018): how the engine and its BSP renderer work, with diagrams.

### Tools

- **Ultimate Doom Builder**, **Eureka** and **SLADE**: the editors from the Introduction. Their manuals and the game configurations they ship list every special they support for each target format. The key bindings, menu names and options in Parts VI and VII were checked against the current UDB and SLADE source code (`UltimateDoomBuilder/UltimateDoomBuilder` and `sirjuddington/SLADE` on GitHub); menus move between versions, so if one is not where this book says, look one menu over or use the program's search.
- **idgames text file template** (`template.txt` in the idgames archive): the standard release notes of Chapter 35.

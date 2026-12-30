# Sloped Town

Sloped Town is a custom map for Metal Gear Online 3: a port of Da Ghwandai Khar from Metal Gear Solid V: The Phantom Pain. It is now its own map and no longer replaces Red Fortress.

**[Download the latest version](../../releases)** (`SlopedTown-v4.3.0.zip`)

## Game modes

| Mode | Standard | Rush |
| --- | --- | --- |
| Bounty Hunter | Yes | Yes |
| Comm Control | Yes | Yes |
| Cloak and Dagger | Yes | Yes |
| Sabotage | Yes | No (MGO3 has no Rush version) |

Sabotage on this map is an alternate version of the mode.

## Requirements

- Metal Gear Online 3 on Steam, latest version (English executable)
- [tpp-mod](https://github.com/alicealys/tpp-mod). Everyone in the match needs it.

## Install

**Coming from the July version?** That one replaced the game's own `00.dat` and `01.dat`. Put your original files back first, or use **Verify integrity of game files** in Steam.

1. Install tpp-mod.
2. Close the game.
3. Extract the zip into your game folder, usually `C:\Program Files (x86)\Steam\steamapps\common\MGS_TPP`. The `usermaps` and `mods` folders go next to `mgsvmgo.exe`:

```
MGS_TPP\
  usermaps\afn1\afn1.dat      the map
  mods\afn1\afn1_tex.dat      high-resolution textures
  mods\afn1\afn1_ui.dat       play area on the iDroid map
  mods\afn1\mod.json
```

If you are joining someone else's match, you don't have to install the map first. When the host has downloads set up, tpp-mod offers to download it as you join.

## Play

1. Start MGO3 and stay at the main menu.
2. Open the tpp-mod console (F10 by default) and enter:

```
loadmod mods/afn1
```

3. The game restarts with the mod loaded. Open the console again and enter:

```
map afn1
```

Without `loadmod` some textures stay blurry and the iDroid doesn't show the play area. Enter `unloadmod` to turn the mod off.

## Host it

Use `afn1` as the map name in your match settings:

```
m_map_name afn1
m_variant 0        // 0 = standard, 1 = Rush
```

- **Dedicated server:** set `fs_mod "mods/afn1"` in `server.cfg`.
- **From your own game:** run `loadmod mods/afn1` at the main menu before you create the match.
- **Automatic downloads:** put the `usermaps` and `mods` folders on a web server and set `sv_base_url` to its address, ending in `/`. The files there must be identical to the host's.

## Good to know

- tpp-mod loads one mod folder at a time. If you also have Wise Village, load the mod that belongs to the map you're playing, or the iDroid shows the wrong play area.
- The map's name only shows in the English version of the game.

## Credits

- Map port: Snow Hunter
- [tpp-mod](https://github.com/alicealys/tpp-mod): alicealys

Unofficial fan project, not affiliated with Konami. The original map and assets are from Metal Gear Solid V: The Phantom Pain.

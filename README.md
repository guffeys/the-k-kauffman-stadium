# The K · Kauffman Stadium

Walk into Kansas City’s ballpark and pick your view. Start in Section 420 behind home plate, step into the batter’s box, or watch the fountains light up from the outfield.

**[Download The K for Mac](https://github.com/guffeys/the-k-kauffman-stadium/releases/download/v2.9.0/The-K-2.9.0-macOS-arm64.zip)** &nbsp; · &nbsp; [First visit guide](First-Visit.pdf) &nbsp; · &nbsp; [Release notes](https://github.com/guffeys/the-k-kauffman-stadium/releases/tag/v2.9.0)

*Version 2.9.0 · 324 MiB · Apple silicon · macOS 13 or later · Offline single-player game*

![A full ballpark as seen from the upper deck behind home plate, with the crown and outfield fountains in view](section-420.jpg)

## Your first inning

- **Take the tour.** Press **Y** for a 40-stop ride. Use the arrow keys to change scenes, then press **E** to step out and explore.
- **Find your seat.** Press **T** to browse 37,903 spectator positions. Search **127 C 9** to see the field from Buck O’Neil’s red seat.
- **Get on the field.** Press **/**, enter **K012** and press **Enter** to try batting practice. For walking directions, use **Shift + Enter** instead.
- **Stay for the lights.** Turn on the crowd with **U**, start a wave with **Shift + U**, and press **N** to go from afternoon to sunset to night.

## Around the park

These screenshots come directly from the game. Use **/** to find any of the 436 destinations by name or game code.

| [![Inside the home dugout, looking out through the railing at the diamond](dugout.jpg)](dugout.jpg) | [![A player warming up by first base in front of the crowd](warmups.jpg)](warmups.jpg) |
| :--- | :--- |
| **Home dugout** · Walk beside the bench and head onto the grass. | **Warmups** · Watch the players throw or visit the home bullpen at **K415**. |
| [![The circular blue carpet and lockers of the modeled Royals clubhouse](clubhouse.jpg)](clubhouse.jpg) | [![Live camera feeds in the CrownVision control room](control-room.jpg)](control-room.jpg) |
| **Clubhouse** · Explore the locker room at **K031** and find the batting tunnels. | **Control room** · Go to **K392** and choose the camera feed for the big screen. |
| [![The golden crown over the center-field scoreboard at sunset](crownvision.jpg)](crownvision.jpg) | [![View across the infield to illuminated fountains at night](night-game.jpg)](night-game.jpg) |
| **CrownVision** · Climb behind the scoreboard at **K109**. | **Fountain deck** · Visit **K093** after dark and use **J** to change the jets. |

## Install and play

1. Download **[The-K-2.9.0-macOS-arm64.zip](https://github.com/guffeys/the-k-kauffman-stadium/releases/download/v2.9.0/The-K-2.9.0-macOS-arm64.zip)**. GitHub’s green **Code** button downloads the gallery and guide only.
2. Double-click the ZIP in Finder. Open **The K 2.9**, then double-click **The K.app**.
3. Press **Enter** to start walking. The app includes the engine and game assets. You can play without an internet connection or account.

This Mac build is signed locally and has no Apple notarization. If macOS cannot verify the developer, review [Apple’s guidance](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac). Only open a download you trust.

<details>
<summary>Verify the download</summary>

Run this command in Terminal from the folder containing the ZIP. Compare the result with [SHA256SUMS.txt](SHA256SUMS.txt) and the digest shown on the release page.

```sh
shasum -a 256 The-K-2.9.0-macOS-arm64.zip
```

</details>

## Controls

| Key | Action |
| --- | --- |
| W A S D and mouse | Walk and look around |
| Shift | Move faster |
| E | Use a lift, take a seat or interact |
| M or L | Open the map or level plans |
| / | Search for a destination or seat |
| F | Fly or land. Space climbs and Q descends |
| P | Save a photo while exploring |
| R | Return to Section 420 while exploring |
| Esc | Go back or pause |

## About the reconstruction

The K is an independent recreation of the 2026 ballpark built with Godot and Blender. Published dimensions and aerial surveys informed the model. Some rooms, connecting passages, ramp centers and seat numbers are estimates. Use the [Royals’ visitor guide](https://www.mlb.com/royals/ballpark/information/guide) for real visits.

This game is unaffiliated with the Kansas City Royals, Major League Baseball and the stadium operator. Names and marks belong to their respective owners. The download includes credits and third-party license notices.

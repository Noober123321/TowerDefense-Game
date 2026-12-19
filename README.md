<div align="center">
  <img src="docs/tower-defense/banner.svg" width="100%" alt="Tower Defense" />
  <p align="center"><img src="docs/tower-defense/badges.svg" width="46%" alt="Unity · C# · Windows · 2D Arcade" /></p>
  <p><a href="#quick-start">Quick start</a> · <a href="#how-to-play">How to play</a> · <a href="#controls">Controls</a> · <a href="#upgrades">Upgrades</a> · <a href="#about-the-project">About the project</a></p>
</div>

The heart stays in the center. You control the shield. Can you survive **all ten waves**?

## Quick start

The repository includes a **Windows build** alongside the source code. You can play without installing Unity.

1. [Download the ZIP](https://github.com/Noober123321/TowerDefense-Game/archive/refs/heads/main.zip) and extract it, or clone the repository.
2. Open the [TowerDefense Game → Game](TowerDefense%20Game/Game/) folder.
3. Run **`2d simple game nr 1.exe`**. Keep the executable in the same folder as the other game files.

## How to play

When a bullet comes from above, press **W** or **↑** to move the shield above the heart. In later waves, some bullets fake their approach. Watch where they end up before you commit to a direction.

<table>
  <tr>
    <td width="50%" align="center"><a href="docs/tower-defense/attack.webp"><img src="docs/tower-defense/attack.webp" width="100%" alt="A bullet approaches from above while the shield is below the heart." /></a><br /><sub><b>Incoming!</b> The shield is on the wrong side.</sub></td>
    <td width="50%" align="center"><a href="docs/tower-defense/block.webp"><img src="docs/tower-defense/block.webp" width="100%" alt="The shield is now above the heart." /></a><br /><sub><b>Ready to block.</b> The shield now covers the top.</sub></td>
  </tr>
</table>

## Controls

| Key | Action |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> or arrow keys | Move the shield up, left, down or right |
| <kbd>R</kbd> | Pause and open the shop |
| <kbd>Q</kbd> | Restart the game |
| <kbd>Alt</kbd> + <kbd>F4</kbd> | Quit the game |

## Upgrades

Each block earns points. Spend your first **100 points** on slower bullets or a higher score bonus, or save up **500 points** for the Energy Shield.

<p align="center">
  <a href="docs/tower-defense/shop.webp"><img src="docs/tower-defense/shop.webp" width="100%" alt="The shop in wave 1 with all four upgrades at level zero." /></a>
</p>

| Upgrade | First level cost | Max level |
| --- | ---: | ---: |
| Heart Enhancement | 250 points | 5 |
| Bullet Slowdown | 100 points | 4 |
| Score Bonus | 100 points | 5 |
| Energy Shield | 500 points | 2 |

**Known issue:** The game sometimes miscalculates the score. Blocking and upgrades still work, but scores may be unreliable when comparing runs.

## About the project

I built **Tower Defense** as a solo school project using **Unity and C#**. The shield mechanic was inspired by the fight against *Undyne the Undying* in *Undertale*.

# EFIR

A survival first-person shooter written in Processing: keep a central flame fuelled until its light covers the whole map.

## 🎓 About

EFIR ("ever", a play on "fire") was the final practical for **CS4303 Video Games** at the University of St Andrews (report dated May 2023). It is a **team project**. The design, implementation and evaluation are written up in [CS4303_Game_Group.pdf](./CS4303_Game_Group.pdf).

## 🎮 What it does

You spawn in a dark land beside a burning but depleting fire. Its light heals you and hurts enemies inside its radius; outside it you suffer the cold and roaming enemies.

* Shoot enemies to make them drop fuel, then shoot the fuel into the flame to make it grow.
* Win by growing the flame until it lights the whole map; lose if you or the flame run out of energy.
* Fuel and health are the same resource, and the larger the flame, the faster it decays.
* Play in first person, or switch to a top-down third-person map view.
* You can also dash (costs some fuel/HP) and block (halves damage but slows you down).

## 🕹️ Controls

| Input | Action |
| --- | --- |
| `Enter` | Start from the title screen |
| `W` `A` `S` `D` | Move |
| `Space` | Dash |
| Left mouse | Shoot |
| Right mouse | Block |
| `Tab` | Swap first/third-person view |
| Scroll | Zoom |
| `H` | Help |

## 🧠 How it works

* **Particle physics:** every entity (player, enemies, fuel, bullets, bushes, fire) is a particle driven by forces, with simulated rotation and damping. New entity types come from inheritance.
* **Procedural map:** terrain heights come from Perlin noise. Bilinear interpolation gives the ground height between vertices, which is also used for bullet-ground collision.
* **Enemy AI:** a simple decision tree switches enemies between roaming, avoiding (near the fire) and attacking.
* **Bullets use gravity**, so you can lob shots at the fire even when it is out of sight.

## ▶️ Run it

1. Install [Processing](https://processing.org/).
2. Open `Game/Game.pde` in the Processing editor.
3. Press Run.

## 🎥 Videos

* [Gameplay_old.mp4](./Videos/Gameplay_old.mp4): earlier version, closer to a normal run.
* [Gameplay_new.mp4](./Videos/Gameplay_new.mp4): latest version, showing more of the interactions (bushes, knockback, new help menu and win/lose screens).

Commentary on both videos is in the report.

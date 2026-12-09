# Advent House

A pink, black and cloud-soft advent calendar for 12–24 December, from Feshi to friends. Tap a door: most days hold a photo card, four hold a small scene (a sweet box, a flower house, a pancake to cook and fireworks).

**Play it:** https://ifesheen.github.io/advent-house/  
**Portfolio page:** https://ifesheen.github.io/#/work/advent-house

![Advent House mockup](mockups/overview.jpg)

## What is in this repository
| Folder | What |
|---|---|
| `index.html`, `style.css`, `js/` | The working app. Plain HTML, CSS and JavaScript, no build step. |
| `photos/` | Put a photo named by the day (for example `12.jpg`) to replace a drawn placeholder. |
| `mockups/` | Presentation mockups: overview, the four scenes, phones. |
| `motion/` | `advent-house-loop.mp4`, an 8-second silent loop of the street. |
| `screens/` | Real screens of the app on desktop and phone. |

There is no written case study for this project, only the short description above.

## Run it locally
```
python3 -m http.server 4240
```
Then open http://127.0.0.1:4240/ (add `?reset` to close all doors again).

## Make it yours
Names, captions and letters are in `js/config.js`. Sound is off until you turn it on. Works by touch on phones: the first tap zooms to a door, the next opens it.

## Mockups
![Scenes](mockups/scenes.jpg)
![Phones](mockups/phones.jpg)

## Motion
[motion/advent-house-loop.mp4](motion/advent-house-loop.mp4)

# Rainline

Explore a rainy neon city in a 3D browser game. Pick a car and a weather setting, cruise through three districts, or watch a looping cinematic tour.

## Play locally

Download the repository, extract the ZIP and open `index.html` in Chrome or Edge with WebGL 2 enabled. Choose **Start drive** to start the game and enable sound. The game works offline.

## Controls

| Key | Action |
| --- | --- |
| WASD or arrows | Accelerate, brake, reverse and steer |
| Space while steering | Drift |
| R | Realign the car |
| 1 / 2 / 3 | Jump to Prism Center, Tideworks or Cloudridge |
| 4 | Toggle the map |
| T | Enter or leave movie tour |
| M | Toggle sound |
| H | Toggle driving controls and HUD |
| Esc | Exit tour, close map or return to garage |

## Project

The single HTML file contains the JavaScript, WebGL 2 shaders and embedded car geometry. The city is generated procedurally and Web Audio synthesizes the sound. There are no external downloads or build steps.

This is a free-drive prototype. The four cars share a base mesh. Traffic follows scripted lanes and racing events are not included.

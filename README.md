# NSCOM Tanks

A TRON-inspired tank combat game built in C for an ESP32 handheld game controller as a collaborative ECEN 330 project. This repository presents the game and my contributions as **Seamus Morrison**.

**[Watch the game running on physical hardware](https://www.youtube.com/watch?v=zdWjaD1V03A)**

## Overview

Navigate a scrolling arena, avoid enemy fire, and destroy all enemy turrets to win. The player tank stays centered on the LCD while the map and other objects scroll around it. Combat includes ricocheting bullets and collectible weapon powerups: multishot, exploding rounds, lasers, and ghost bullets that pass through walls. A HUD displays health and the current powerup, and the game includes menus, music, and win/lose feedback.

| Control | Action |
| --- | --- |
| Joystick | Aim the tank; navigate menus |
| Hold B + joystick | Move in the direction of aim |
| A | Fire; select a menu item |
| Menu | Return from gameplay to the menu |

The completed gameplay is single-player. The academic repository also contains networking experiments and multiplayer state scaffolding. Multiplayer is disabled in the final menu and was not completed because, as explained in the video, the ESP32 doesn't have enough RAM to run both the framebuffer and multiplayer-over-wifi communication.

## My contributions

My primary responsibility was the player tank and its combat mechanics. The work below is supported by my commits in the collaborative repository:

- **Tank movement and rendering:** Implemented the tank state machine, joystick dead zone, normalized movement and aiming, and direction-dependent tank geometry using vector and matrix helpers. Integrated player movement with the scrolling world offsets.
- **Tank collision handling:** Added and refined wall collision checks using 16 points around the tank, with separate restrictions on horizontal and vertical movement.
- **Firing and weapon integration:** Implemented tank firing with a cooldown and connected standard rounds, multishot, exploding rounds, lasers, and ghost rounds to the existing projectile and powerup systems. Integrated powerup pickup into the tank and limited each pickup to three shots, updating the HUD when it expires.
- **Laser system:** Implemented laser tracing, wall reflections, segment rendering, lifetime management, and collision checks against the player and turrets. Bounded tracing work to keep laser firing from dominating frame execution time.
- **Gameplay reliability:** Added projectile lifetime limits and a null-pointer guard for out-of-map tile lookups. Changed firing to use button rising edges, prevented ordinary shots from spawning through nearby walls, corrected laser damage beyond its intended segments, and adjusted exploding-round balance.

This was a team project. Nathan Ford implemented substantial parts of the surrounding game, including the tilemap, base bullet system, turrets, menus, HUD, input management, and audio integration. My work built on and connected with those systems. Finn Morrison did the music/SFX and another classmate named Cole did the main-menu art; the shared peripheral components also form part of the project's foundation.

## Hardware

| Component | Configuration |
| --- | --- |
| Microcontroller | ESP32, configured for a 240 MHz CPU clock; C firmware using ESP-IDF and FreeRTOS |
| LCD | ILI9341, 320 × 240 pixels, RGB565 color; SPI2 configured at 40 MHz |
| Joystick | Two analog axes on GPIO 34/35, read through ADC1 channels 6/7 with startup center calibration |
| Buttons | GPIO inputs for A, B, Menu, Option, Select, and Start; software input debouncing |
| Audio | Internal 8-bit DAC output on GPIO 26, with sound-device enable on GPIO 25; the selected driver uses a hardware timer to play samples through the controller's audio output |
| Memory | 4 MB flash configuration; ESP32 on-chip SRAM is 520 KB, shared by instructions and data; the RGB565 framebuffer alone uses 153,600 bytes (150 KiB) of DMA-capable RAM |
| Soundtrack storage | 567,380 unsigned 8-bit samples at 5 kHz, stored as a constant array in the firmware image |

Pin mappings and project settings come from the academic repository. The SRAM capacity is specified in the [Espressif ESP32 datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf); it is not a measurement of free application heap.

## Implementation

### Game loop and rendering

Startup initializes the LCD, inputs, modem interface, and optional looping soundtrack, then enables the framebuffer and initializes the game state machine. Each main-loop iteration samples and debounces inputs, advances the game state, and sends the framebuffer to the LCD.

During single-player gameplay, the game draws the tilemap and ticks bullets, the player tank, lasers, powerups, turrets, and the HUD. Game states handle the splash screen, menu, gameplay, credits, and end-of-game feedback. The loop records the largest observed iteration time with the ESP32 microsecond timer for worst-case execution time (WCET) monitoring; it is not a fixed-rate timer-driven simulation.

Rendering uses one full-screen RGB565 framebuffer allocated from DMA-capable memory. The map renderer skips drawing off-screen tiles. World coordinates and camera offsets keep projectiles and laser segments aligned as the player moves, while the tank is drawn at screen center.

### Peripheral configuration and memory management

The LCD uses SPI transfers with DMA support. The joystick uses calibrated ADC readings, while GPIO buttons pass through the input manager. Audio playback runs from a hardware-timer callback, allowing the soundtrack to continue while the main loop updates the game.

Projectile storage is bounded: the game uses a static pool of 30 bullets and six laser segments rather than allocating each shot dynamically. Bullet lifetimes and laser tracing limits also bound how long these resources stay active and how much work a shot can trigger. Startup diagnostics report free heap, available DMA-capable memory, and the largest contiguous DMA allocation.

The soundtrack makes flash capacity a practical constraint. The project documents selecting ESP-IDF's **Single factory app (large), no OTA** partition layout to fit the firmware, or disabling music to reduce the image size. That flash partition change is separate from the RAM needed for the framebuffer.

## Engineering challenges

| Challenge | Solution |
| --- | --- |
| Moving and aiming against a scrolling map | I used normalized direction vectors and shared camera offsets to connect tank motion, drawing, and projectile spawn positions. |
| Tank movement and shots crossing walls | I refined the tank's perimeter collision sampling and movement restrictions, then added checks along the barrel before firing ordinary weapons. Ghost rounds intentionally retain wall traversal. |
| Reflected lasers causing expensive frames | I capped the laser pool at six segments and tracing at 1,000 iterations across a firing chain, and added geometric segment/circle collision checks instead of checking every point along the beam. |
| Stray projectiles persisting outside the map | I added a 100-tick travel limit and guarded missing tile lookups so bullets could expire without dereferencing a null tile pointer. |
| Entering gameplay accidentally firing a shot | I switched tank firing to the input manager's rising-edge event, so holding the menu-selection button does not immediately fire on entry. |
| Fitting graphics and music into embedded memory | The team used a larger application partition for the soundtrack, a single framebuffer, static projectile pools, and heap/DMA diagnostics to manage storage and RAM constraints. |

## Demonstration

[Watch the physical-hardware demonstration on YouTube](https://www.youtube.com/watch?v=zdWjaD1V03A).

## Source availability

The source code is maintained in a **private collaborative academic repository**, `NSCOM-tanks`. This separate repository contains portfolio documentation and the demonstration link. It does not redistribute the collaborative source code or assets.

<img src="media/icon.png" width="96" alt="Precious Chase icon">

# Precious Chase

An endless runner for iPhone. A thief has your ring and a goblin horde is right behind you: swipe, jump and slide through five biomes and catch him.

**Status:** version 1.0 was submitted to App Review on 16 December 2026.
**Case study with gameplay video:** https://isaanilkoca.github.io/precious-chase.html

<p>
<img src="media/01-home.jpg" width="170" alt="Home screen">
<img src="media/02-sword.jpg" width="170" alt="Running with a sword">
<img src="media/04-wraith.jpg" width="170" alt="Ember Caverns">
<img src="media/05-colossus.jpg" width="170" alt="Frostbound Hollow">
</p>

## About this repository

This repository hosts the game's public pages (privacy policy, terms, support), served at https://isaanilkoca.github.io/PreciousChase/. The game is a commercial product, so its source code is in a private repository.

## Features

- Five biomes, three weapons (sword, hammer, lasso), allies and three kinds of enemies to chase
- Courses generated from a seed, with difficulty that grows with distance
- Daily missions and a 30-tier season
- 2 Game Center leaderboards and 7 achievements
- English and Turkish
- No ads, no loot boxes, no data collection

## Tech stack

| Area | Technology |
|---|---|
| Gameplay | SpriteKit |
| Interface | SwiftUI, Observation |
| Purchases | StoreKit 2: 9 products, restore and refund handling |
| Social | GameKit (Game Center) |
| Art | Core Graphics, drawn in code |
| Sound | AVAudioEngine, synthesised at runtime |
| Tests | Swift Testing, 32 unit tests |
| Release | `xcodebuild` archive and upload, TestFlight, App Store Connect |

No third-party libraries. Requires iOS 17 or later.

## Architecture

```
SwiftUI screens ── GameSession (@Observable) ── ChaseScene (SpriteKit: drawing, sound, haptics)
                                                     │ reads state and events
                                                EndlessCore (plain Swift: physics, courses, scoring)
```

The game rules do not depend on SpriteKit, so they can be unit tested.

## How it was built

Concept, decisions and device testing by İsa Anıl Koca, developed with Claude Code as an AI pair programmer.

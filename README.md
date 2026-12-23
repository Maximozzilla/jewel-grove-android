# NoPop Jewel Grove (Android)

A family-friendly match-3 puzzle for Android: swap garden gems on an 8×8
board, line up three or more of a kind, and clear **30 levels across 5 garden
themes**. Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Jewel Grove is part of the NoPop family; every NoPop title keeps this promise.

## Features

- **30 levels in 5 garden themes** (6 levels each). Every level has a score
  target and/or a "collect N gems of a colour" goal inside a move limit.
  Difficulty ramps gently: 4 gem colours at the start, up to 6 by the end,
  with tighter move limits. Finish a level to unlock the next; locked levels
  are greyed out with a lock. Each level earns up to ★★★ based on your score
  and spare moves, and progress, stars and best scores are saved on-device.
  Any unlocked level can be replayed at any time — there are no lives or
  energy timers, so losing just means "try again".

  | Levels | Garden theme | Gem colours | Moves |
  |---|---|---|---|
  | 1–6 | Dawn Meadow | 4–5 | 26–25 |
  | 7–12 | Fern Hollow | 5 | 24–23 |
  | 13–18 | Blossom Terrace | 5–6 | 22–21 |
  | 19–24 | Twilight Orchard | 6 | 20–19 |
  | 25–30 | Starlit Conservatory | 6 | 18–17 |

- **Special gems**: match 4 to grow a striped gem that blasts a whole row or
  column when matched (or double-tapped); match 5 to grow a star gem — swap
  it with any gem to clear every gem of that colour. Blasts chain into each
  other, and cascades multiply your score.
- **Forgiving by design**: an invalid swap bounces back without costing a
  move, the board reshuffles itself if no move is possible (no popup), and
  if you pause to think, two gems wiggle as a gentle hint after a few
  seconds.
- **Accessible gems**: each of the six gem kinds has a distinct shape
  (circle, diamond, hexagon, leaf, pentagon, rounded square) as well as a
  distinct colour, so the game works by shape alone.
- **Look & feel**: glossy gems with smooth swap, pop and gravity animations,
  themed garden backgrounds, a menu and level select with
  stars and locks, and a small dimmed corner HUD (level, moves, goal
  progress) — no popups in the middle of the screen during play. The pause
  screen only appears when you tap pause; win/lose screens appear only after
  the level ends.
- **Touch-first**: tap-tap or swipe to swap, haptic feedback and sounds with a mute toggle.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

## Install

Copy `JewelGrove-v1.1.apk` to the phone and open it. Android may ask you to allow installs from your file manager/browser once.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or pick any
   unlocked level from **Levels**.
2. Swap two neighbouring gems — tap one then its neighbour, or swipe a gem
   towards its neighbour. Line up 3 or more of a kind to clear them; gems
   fall and refill, and chain reactions (cascades) multiply your score.
3. Reach the score target (and any collect goal shown in the top bar) before
   your moves run out. Spare moves turn into bonus points and stars.
4. Match 4 for a striped line-blast gem, match 5 for a star gem. Double-tap
   a special gem to fire it, or swap a star gem with any gem to clear that
   colour.

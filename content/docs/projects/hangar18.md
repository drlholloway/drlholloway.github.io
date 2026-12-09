---
title: "Hangar 18"
description: "Hangar 18 records what your car reports over a Bluetooth OBD-II adapter and keeps it as a plain log to analyze, with live charts, trouble codes and a garage of cars."
summary: "Record and chart what your car reports over OBD-II."
date: 2026-12-08T09:00:00-06:00
lastmod: 2026-12-09T09:00:00-06:00
draft: false
slug: "hangar18"
menu:
  docs:
    parent: "projects-35a2864c314e4367eb1684bfe126a967"
    identifier: "hangar18-6fd9b66143f6775cafd8f013f01f58a8"
weight: 90
toc: true
seo:
  title: "Hangar 18, an OBD-II Data Logger"
  description: "An Android and macOS app that logs a car's OBD-II data over Bluetooth or USB, charts it live, and keeps every session as a plain JSON Lines file."
  canonical: "" # custom canonical URL (optional)
  noindex: false # false (default) or true
---

**Source:** [github.com/drlholloway/hangar18](https://github.com/drlholloway/hangar18) (Flutter and Dart, AGPL-3.0) · **Docs:** [the wiki](https://github.com/drlholloway/hangar18/wiki)

**Platforms:** Android and macOS.

## Why

When a car stumbles or makes a noise, the clues are in what its engine
controller reports at that moment. Most OBD-II apps show you a gauge and then
throw the numbers away. I wanted every reading kept as a plain log I could
look at afterward, chart, and analyze.

## What it does

- **Connects to ELM327-style adapters.** Classic Bluetooth and Bluetooth LE
  on Android; Bluetooth LE, paired classic adapters and USB cables on macOS.
- **Records everything.** Every command and reply from the moment it
  connects: the VIN, supported parameters, stored, pending and permanent
  trouble codes, the freeze frame, then live data until you stop.
- **Live gauges and charts.** Pick the signals and watch them against time.
  Saved sessions chart the same way, with zoom, and the route of a drive can
  be colored by any signal.
- **Marks.** Tap to mark a moment while driving ("stumble", "noise") and it
  lands in the log with its timestamp.
- **A garage.** Several cars, each with its own setup, picked by VIN when you
  connect.
- **Trouble codes in plain language.**
- **No accounts, no network.** Logs stay on the device until you share them.

## Reads only

Hangar 18 never changes anything on the car, with one deliberate exception:
**Clear codes**, which sits behind a dialog that says exactly what will be
erased.

## How it is built

The code is a Dart pub workspace: protocol, transport, log and device
packages in pure Dart, a command-line tool, and the Flutter app. Each session
is one JSON Lines file with the raw replies and the decoded values side by
side, and the CLI summarizes a log or turns it into CSV for plotting.

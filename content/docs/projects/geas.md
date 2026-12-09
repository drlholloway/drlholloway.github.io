---
title: "Geas"
description: "Geas is a personal task manager for Android, macOS and Linux that keeps your tasks as Markdown files in a private GitHub repository you own."
summary: "A task manager that syncs through your own GitHub repo."
date: 2026-11-08T09:00:00-06:00
lastmod: 2026-12-09T09:00:00-06:00
draft: false
slug: "geas"
menu:
  docs:
    parent: "projects-35a2864c314e4367eb1684bfe126a967"
    identifier: "geas-8e65ca33bdebbbde333815df3014097d"
weight: 80
toc: true
seo:
  title: "Geas, a Task Manager Synced Through GitHub"
  description: "A personal task manager for Android, macOS, Linux and the command line, with tasks stored as Markdown in a private GitHub repo."
  canonical: "" # custom canonical URL (optional)
  noindex: false # false (default) or true
---

**Source:** [github.com/drlholloway/geas](https://github.com/drlholloway/geas) (Flutter and Dart, AGPL-3.0) · **Docs:** [the wiki](https://github.com/drlholloway/geas/wiki)

**Platforms:** Android, macOS, Linux, and a `geas` command-line tool.

## Why

I wanted a task manager in the spirit of TickTick without handing my lists to
another hosted service. Geas keeps every task as a plain Markdown file in a
private GitHub repository I own, so my tasks are readable, searchable and
backed up without the app. The name comes from Irish myth, where a *geas* is a
binding obligation you break at your peril.

## What it does

- **Tasks.** Lists, tags, due dates with optional times, priorities,
  checklists and notes, with Inbox, Today and Next 7 days views.
- **An Eisenhower matrix.** Do, Schedule, Delegate and Drop, one quadrant per
  priority. Drag a task between quadrants to change its priority.
- **Reminders** when a task comes due, and an Android home-screen widget for
  ticking tasks off without opening the app.
- **Order and package tracking.** Vendor and order number on a task, and
  packages with the carrier worked out from the tracking number.
- **A simple health tracker** for personal use.
- **Sync through GitHub** with a per-task merge, so edits made on two devices
  combine instead of overwriting each other.
- **No server and no account** beyond GitHub. Each device gets its own token
  that can reach only the tasks repo.

## How it is built

A Flutter app and a Dart command-line tool share one core package for the
task file format, search and sync. Every CLI command syncs with GitHub first
and pushes what it changed, and an `--offline` mode works on the local copy
until the next sync.

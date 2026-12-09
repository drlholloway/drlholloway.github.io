---
title: "sch2kicad"
description: "sch2kicad turns a schematic image or a guitar-pedal build document into a KiCad 10 schematic, checked pin for pin against the drawing before it is called ready."
summary: "From a schematic image to a verified KiCad schematic."
date: 2026-11-17T09:00:00-06:00
lastmod: 2026-12-09T09:00:00-06:00
draft: false
slug: "sch2kicad"
menu:
  docs:
    parent: "projects-35a2864c314e4367eb1684bfe126a967"
    identifier: "sch2kicad-2aaad270009f8cab25f46f04ba2cc505"
weight: 70
toc: true
seo:
  title: "sch2kicad, Schematic Image to KiCad"
  description: "A CLI and Claude Code skill that converts schematic images, PDF build documents and stripboard layouts into verified KiCad 10 schematics."
  canonical: "" # custom canonical URL (optional)
  noindex: false # false (default) or true
---

**Source:** [github.com/drlholloway/sch2kicad](https://github.com/drlholloway/sch2kicad) (Python, AGPL-3.0)

**Platforms:** macOS and Linux, with KiCad 10 and Claude Code.

## Why

Most of the circuits I want to build or lay out exist only as a picture: a
PNG on a forum, a page in a PDF build document, a stripboard layout. Redrawing
one in KiCad by hand takes an evening, and a single misread pin turns into a
board that doesn't work. I wanted the redrawing done for me and, more than
that, checked.

## What it does

- **Reads the source.** Give it a schematic image, a PDF build document from
  PedalPCB, Aion FX or Parasit Studio, or a Chuck's Boneyard post, and it
  extracts the schematic page with OCR and junction dots for Claude to read.
- **Builds the schematic.** A KiCad 10 project in the Pedal Division library,
  through-hole or SMD, with footprints assigned and the layout tidied so no
  label, flag or wire overlaps another.
- **Saves the blocks.** Each functional block (tone stack, gain stage,
  buffer) also comes out as its own schematic to copy into other designs.
- **Reads stripboard too.** A vero or tagboard layout is read hole by hole,
  and the schematic is checked to connect exactly what the board connects.

## What "verified" means

The checker never trusts the code that wrote the file. It asks KiCad for the
netlist of the finished schematic and compares it pin for pin with the
reading, runs KiCad's electrical rules check, and confirms every footprint
exists. Then it reads the original drawing a second time, tracing the ink
itself, and reports any net the drawing joins or splits differently. When the
build document has a parts list, every value is checked against it as well.
Anything uncertain, like a transistor whose lead order isn't known, keeps the
result marked **NOT READY** until a person settles it.

## How it is built

It is a Claude Code skill backed by a Python command-line tool of the same
name. Claude does the reading, and the tool does everything that has to be
exact: building the files, tracing the drawing, and checking the result with
KiCad's own command-line tools.

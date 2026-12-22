---
description: Score a running UI with PixelJury, fix what it finds and report the change in score
argument-hint: "[url] [target-score]"
allowed-tools: Bash(npx pixeljury:*), Read, Edit, Write
---

Check and improve the UI at ${1:-http://localhost:3000} by following `AGENTS.md`, with a target score of ${2:-85}. Start with:

`npx pixeljury review ${1:-http://localhost:3000} --provider mock`

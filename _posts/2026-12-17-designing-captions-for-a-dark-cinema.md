---
layout: post
title: Designing captions for a dark cinema
date: 2026-12-17 12:00:00 +1100
description: Timing, legibility, and recovery in a second-screen caption prototype
categories: design
created: 2026-12-17
last_edited: 2026-12-17
tags: [accessibility, captions, swiftui]
---

I worked on [Caption]({{ '/projects/caption/' | relative_url }}) around a simple constraint. Someone looking down at their phone during a film should be able to find the current line quickly and look back up. If the phone is bright, the text is hard to scan, or the captions run ahead, that second screen starts competing with the film.

The prototype gives portrait and landscape different jobs. In portrait, you can choose a translation and set up the timing. In landscape, the caption text takes over the screen during playback. Putting the original and translated lines together creates a timing problem of its own. They often break at different points in a sentence. Both tracks follow the same film clock, with each choosing its current cue independently.

The trickiest interaction happens before the first line. If the film is already playing, how does the phone know where to start? The prototype can briefly listen to the soundtrack and match it to a known reference. I checked that flow on an iPhone with one demo film. If the match fails, the viewer can still start manually and nudge the time a second at a time. The same controls also work when microphone access is unavailable.

That fallback matters in a cinema because the film keeps moving while the phone is figuring things out. I wanted a viewer to be able to recover in place and get back to the scene.

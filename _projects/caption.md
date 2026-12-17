---
layout: page
title: Caption
description: an iPhone prototype for reading bilingual captions in a cinema
permalink: /projects/caption/
importance: 2.5
category: work
related_publications: false
created: 2026-12-17
last_edited: 2026-12-17
tags: [accessibility, swiftui, audio]
---

Caption is a SwiftUI prototype for following a film on a second screen. It displays the original captions and a selected translation on an iPhone, with a low-light reading view for the cinema. The viewer can start the captions with the film, use the soundtrack to synchronise them, and make small timing corrections by hand.

{% include figure.liquid path="/assets/img/caption-bilingual-player.png" alt="Caption's low-light iPhone player with English captions and Simplified Chinese selected" caption="The portrait player lets the viewer choose a translation and adjust timing. The landscape view gives the captions the full screen." max-width="340px" %}

## How it works

- **One film clock.** The original captions and the translation can break dialogue into different segments. Each track looks up its own active cue from the same playback time.
- **Soundtrack alignment.** With the viewer's permission, the app listens briefly and uses ShazamKit to match the audio against a reference for the demo film. A successful match sets the caption timeline to the corresponding point.
- **Manual timing.** The viewer can start, pause, seek, or nudge the captions by a second. Those controls stay available if the microphone is unavailable or the match times out.

## What I checked

I checked the prototype on a physical iPhone using a local demo of _Cosmos Laundromat_. The phone detected the soundtrack, started caption playback at the matched time, and displayed both tracks in sync in portrait and landscape. The demo covers a single film on the device. Its caption tracks and audio reference are handled locally.

I wrote about the interface decisions in [Designing captions for a dark cinema]({% post_url 2026-12-17-designing-captions-for-a-dark-cinema %}).

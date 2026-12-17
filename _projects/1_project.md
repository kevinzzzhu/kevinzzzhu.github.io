---
layout: page
title: PickNPlay
description: helping groups choose board games using ranked preferences and a shared display
importance: 1
category: work
related_publications: false
last_edited: 2026-12-17
---

I started this project from a very practical frustration: choosing a board game with a group sounds simple, but in reality it is often slow, messy, and sometimes unfair. People have different preferences, different energy levels, and different constraints (time, player count, complexity), and a lot of decisions are made by whoever speaks first or loudest.

At the same time, I have been working in HCI and computational social choice, so I keep asking the same question: can we make group decisions feel fairer and easier without removing human control?

## Why this project

Board game selection is a good micro world for collective decision-making. It is social, fast, and full of trade-offs. Existing tools usually focus on filtering and recommendation, while algorithm-focused systems often optimise outcomes but do not help people understand the process.

I want something in the middle: a system that is computationally strong, but still human-centred, transparent, and socially comfortable to use.

## What I built

PickNPlay is a working research prototype with three views that share the same room.

- **Host view.** The host creates a room, puts together a list of games, and opens voting. The list can come from a saved game pool or a BoardGameGeek collection.
- **Player view.** Each player joins on a phone and ranks the games they're willing to play. A player can also indicate which games they can teach.
- **Station.** A shared screen gives the group a place to follow the session and see the result. It also supports scanning a game box and interacting with Boardot, the spoken facilitator.

For example, imagine six friends choosing games with four-seat limits. The host can cap the number of tables at two, and everyone ranks their choices on their phones. The Z3 solver uses the game capacities, eligible choices, and room settings to find an assignment. The group can then see which game and table each player has been assigned. If the room can't be seated under the selected cap, the host can revise it.

Boardot handles common voice commands locally in the browser. For questions that need more context, it can draw on the room state to talk through the options. I also built a small barcode mapper so the research team could scan box images, check suggested BoardGameGeek matches, and save the confirmed links for use at the Station.

<a class="pnp-teaser" href="{{ '/projects/picknplay-wireframe/' | relative_url }}">
  <span class="pnp-teaser-icon">🗺️</span>
  <span class="pnp-teaser-body">
    <strong>Explore the interactive wireframe</strong>
    <span>Explore the original mobile design across four phases</span>
  </span>
  <span class="pnp-teaser-arrow">&rarr;</span>
</a>

## Research direction

My goal is to improve usability and accessibility of social choice in casual group settings, with a focus on:

- understanding of mechanism logic,
- trust in outcomes,
- perceived procedural fairness,
- and social cohesion while deciding as a group.

Current research questions include:

1. How can interactive visualisation improve engagement and understanding in social-choice-supported group decisions?
2. How do active and passive interaction modes change trust, fairness perception, and social experience?
3. How should social choice results be communicated so people feel informed rather than controlled?
4. How far can AI facilitation go while still preserving participants' sense of control?

## Project structure

The thesis is organised as:

1. Background and related work (social choice, fair allocation, visualisation, human-centred AI)
2. Requirement analysis and overall system concept
3. System design and architecture (PickNPlay + Boardot)
4. User study and evaluation (usability, fairness, trust, cohesion)
5. Conclusions, limitations, and future directions

## Current status

The thesis was completed in mid 2026 as my Master's advanced research project. A paper based on it is now under review for CHI 2027.

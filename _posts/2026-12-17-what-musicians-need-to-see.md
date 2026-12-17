---
layout: post
title: What musicians need to see while an AI plays
date: 2026-12-17 14:00:00 +1100
description: Following the exchange between a performer and a musical machine-learning system
categories: research
created: 2026-12-17
last_edited: 2026-12-17
tags: [impsy, nime, creative-ai]
---

In [my April post]({% post_url 2026-04-03-last-teaching-break %}), I asked what we miss when we make language the main way to interact with AI. My honours project gave me a concrete version of that question. If I'm improvising with a model, I can play a phrase and listen to what comes back. When the response surprises me, I also want to know whether the system heard what I played and which model produced the reply.

{% include figure.liquid path="/assets/img/impsy-improvisation-visualisation.jpg" alt="IMPSY's improvisation view with separate visualisations for the performer and the model" caption="The live view shows the performer's input and the model's output separately." %}

In the [IMPSY web interface]({{ '/projects/impsy-interface/' | relative_url }}), I put the two sides of that exchange on the same screen. You can see the incoming controller data and the generated response as they happen. If you want to change what the model learns from, you can inspect the performance logs, choose training material, train or select a model, and return to playing. Those controls make the consequences of an earlier choice easier to investigate after an unexpected reply.

The exploratory study suggested that participants could follow the real-time exchange more easily with visual feedback. Learning how training choices shape a response still took time. That distinction has stayed with me. Showing what's happening can help a musician get their bearings. Giving them a way back to the data and model lets them decide what to change for the next sound.

Charles Martin and I published this work at NIME 2026. [Read the paper and find the presentation video in the NIME proceedings](https://nime.org/proceedings/2026/nime2026_102.html).

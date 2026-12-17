---
layout: page
title: Clinic Booking Assistant
description: a React prototype for appointment booking, chat, and staff handover
img: /assets/img/clinic-booking-form.png
permalink: /projects/clinic-booking-assistant/
importance: 2.6
category: work
related_publications: false
created: 2026-12-17
last_edited: 2026-12-17
tags: [react, typescript, design-systems, ai-agents]
---

This prototype explores two ways to book an appointment at a fictional allied health clinic in Brisbane. A client can use the booking form to choose a practitioner and time, or ask a chat assistant to find a slot. Staff have a console for checking bookings and following up on conversations handed over to them.

{% include figure.liquid path="/assets/img/clinic-booking-form.png" alt="Booking form showing practitioner cards and available times for the selected practitioner" caption="The booking form lets clients browse practitioners by discipline before choosing a time." %}

## From conversation to booking

The chat assistant uses a deterministic mock model and four tools for practitioner search, availability, booking, and staff handover. The form and chat share the same mock booking API, so both can handle a slot becoming unavailable before the client confirms.

{% include figure.liquid path="/assets/img/clinic-booking-chat.png" alt="Chat assistant showing a list of available appointment times" caption="The chat view lets the client discuss options before confirming a slot." %}

The staff console shows where a booking came from and why a conversation was handed over. All three views share a small React and TypeScript design system with light and dark themes and components documented in Storybook. The clinic records and conversations shown here use synthetic data.

{% include figure.liquid path="/assets/img/clinic-booking-staff.png" alt="Staff console with bookings, handovers, webhook deliveries, and usage counts" caption="The staff view brings bookings and handovers into the same workspace." %}

## How I directed the build

I set the brief and approved the plan. Claude Opus led integration and review, and Gemini workers implemented the interface and design system, the simulated backend and agent loop, and the tests across two separate worktrees. A second review turned failures such as shifted appointment times and booking the wrong slot into regression tests.

I unpacked two of those failures in [What broke when an AI agent tried to book an appointment]({% post_url 2026-12-17-what-broke-in-the-booking-assistant %}).

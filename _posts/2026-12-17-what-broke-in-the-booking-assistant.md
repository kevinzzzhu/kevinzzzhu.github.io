---
layout: post
published: false
title: What broke when an AI agent tried to book an appointment
date: 2026-12-17 13:00:00 +1100
description: Two booking bugs that only made sense when we followed the whole interaction
categories: development
created: 2026-12-17
last_edited: 2026-12-17
tags: [ai-agents, testing, react]
---

In the [Clinic Booking Assistant]({{ '/projects/clinic-booking-assistant/' | relative_url }}), a client can book a time on a form or ask a simulated chat assistant to do it. During review, two failures stood out. In both cases the software appeared to work, right up to the point where you checked what it had actually booked or displayed.

## The right time on the wrong day

In one test conversation, the client asked for the 10:30 slot. When that day's slot was gone, the assistant silently chose 10:30 the next day. The booking itself was valid according to the schedule. The conversation made it clear that the client had asked for a specific appointment.

The regression test follows the conversation across turns. If the requested slot is unavailable, the client gets to choose again. Moving the date requires another decision from the client.

## A Brisbane appointment displayed in Sydney time

The mock clinic is in Brisbane. One view formatted its appointments using Sydney time, so during daylight saving a 9 am slot could appear as 10 am. The discrepancy surfaced when reviewers compared the same booking across pages.

The fix made the clinic's time zone explicit wherever a slot is displayed. The tests cover dates in December and May so the offset difference is exercised across seasons.

I set the brief and directed the work with coding agents. These two cases changed what I looked for in the reviews. A useful check starts with what the client saw or asked for, then follows that detail all the way through to the confirmed booking.

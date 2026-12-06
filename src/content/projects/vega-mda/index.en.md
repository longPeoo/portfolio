---
title: VegaMDA
summary: "An AI-powered maritime monitoring platform: it tracks vessels in near real time from multiple data sources to show what is happening at sea."
role: Front end & system integration
capabilities:
  - title: Tracks vessels in near real time
    text: Identifies each vessel, with its technical specifications, voyage status and historical tracks.
  - title: Detects vessels in satellite imagery
    text: AI detects and classifies vessels in high-resolution optical and SAR satellite imagery, including vessels that are not transmitting and in bad weather.
  - title: Analyses vessel behaviour
    text: Points out suspicious operating patterns such as loitering or AIS spoofing, and raises an alert when a vessel leaves its route.
  - title: Monitors strategic zones
    text: Users draw their own areas of interest, then play back history to compare current activity with the earlier baseline.
  - title: Predicts vessel trajectories
    text: Uses multi-year data to find behavioural trends and produce predictions.
  - title: Reports automatically
    text: Ingests, processes and analyses multi-source data at regular intervals. Key maritime events are collected into a timeline.
contributions:
  - title: The entire interface
    text: I built the whole VegaMDA interface, meaning every screen people use to track vessels and read the analysis results.
  - title: Front end to back end
    text: I connected the interface to the back-end services, so vessel data and analysis results reach the user's screen.
  - title: Authentication and permissions
    text: I built sign-in and access control, which decide who gets into the system and what they can see and do once inside.
  - title: Back-end review and fixes
    text: I reviewed the back-end services and fixed what needed fixing.
tags:
  - Maritime surveillance
  - Vessel tracking
  - AI analysis
links:
  - label: Open the VegaMDA page
---

VegaMDA stands for Vega Maritime Domain Awareness, the AI-powered maritime monitoring platform from VegaCosmos. VegaMDA combines several data sources, including the AIS signals vessels broadcast and satellite imagery, to track vessels in near real time and show users what is happening at sea.

According to the product page, VegaMDA tracks more than 250,000 vessels, has measured 3.6 million km² of areas of interest, and monitors around the clock, worldwide.

VegaMDA also sees vessels that have switched off their transponders. A vessel that sends no AIS still shows up in satellite imagery, and the system matches the two sources against each other to find it.

The product page also describes the next step, the Geo-AI Agent: users ask in natural language in place of complex filters. VegaMDA is one of the on-demand solutions of [GEOHUB](/en/space/geohub).

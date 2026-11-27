---
# Sequence ID (lowest number (0) appears first on the page)
sequence_id: 7

# Season (pages for the appropriate season will automagically pool all speakers that gave a talk in the season)
season: fall2026

# Name of the speaker
name: "Andrea Tagliasacchi"

# Link to the speaker's webpage
webpage: https://theialab.ca/

# Primary affiliation of the speaker
affil: "Simon Fraser University"
# Position at the primary affiliation
position: "Associate Professor"
# Link to the speaker's primary affiliation
affil_link: https://theialab.ca/

# Secondary affiliation of the speaker
affil2: "Wayve Labs"
# Position at the secondary affiliation
position2: "Principal Scientist"
# Link to the speaker's secondary affiliation
affil2_link: https://wayve.ai/

# An image of the speaker (square aspect ratio works the best) (place in the `assets/img/speakers` directory)
img: andrea_tagliasacchi.webp

# Talk title
title: "Where Does the Geometry in a World Model Come From?"

# Date of the talk
talkdate: 26 November 2026

# Time of the talk
talktime: 11:00 hrs ET

# Link to the talk
talklink: https://www.youtube.com/embed/TKKgS91k0MQ

# Talk abstract
abstract: |-
  How much geometry should we build into a world model, and how much can it learn from what it sees? We can make 3D structure explicit in the representation, teach a network to predict it from 3D annotations, or ask how much it can infer from the abundance of video on the internet. The right mix remains an open question. I’ll present three recent results from my group that have shaped how I think about it. First, I’ll show how choosing which geometric primitives to smooth, and how to smooth them, gives us a general recipe for building geometric inductive biases into differentiable rendering (Spaghetti Splatting). Next, I’ll connect feed-forward geometry models to classical nonlinear optimization by showing how a forward pass can play the role of a solver iteration, jointly refining camera poses and scene geometry (Solv3R). Finally, I’ll show how we adapt a video model to generate consistent views from a rig of cameras as they move together through a scene, using a shared 360° panorama to remember what leaves an individual camera’s field of view (Gazer). I’ll close by sketching how these seemingly separate approaches could come together in a single world model.
---

<!-- Whatever you write below will be disregarded -->

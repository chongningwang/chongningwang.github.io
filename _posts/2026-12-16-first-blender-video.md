---
layout: post
title: My First Video with Blender
date: 2026-12-16 12:00:00 +0800
description: In my first Blender animation, robots build homes on Mars and bring an elderly woman a cup of tea.
tags: ai blender
categories: blog
---

After making my <a href="{{ '/blog/2026/first-ai-math-video/' | relative_url }}" style="text-decoration: underline; text-underline-offset: 0.2em">video about the abc conjecture</a> with Manim, I wanted to try 3D animation. Here’s my first video made with **Blender**, _Imagining the Future_ (未来畅想).

On Mars, robots have already built homes for the first residents, who are still on their way. Back on Earth, a robot brings an elderly woman a cup of tea just as she puts down her book.

<figure class="mb-4">
  <a href="https://www.bilibili.com/video/BV122yTzFEi8" aria-label="Watch Imagining the Future on Bilibili">
    <img src="{{ '/assets/blog/imagining-the-future/cover.jpg' | relative_url }}" alt="A small robot flying over a settlement on Mars" width="1920" height="1080" style="display: block; width: 100%; height: auto; border-radius: 0.5rem">
    <span class="d-block mt-2" style="text-decoration: underline; text-underline-offset: 0.2em">Watch on Bilibili</span>
  </a>
  <figcaption>Chinese narration · 1:15</figcaption>
</figure>

## Animating a cup of tea

I used **GPT-6.3-Astra** to write Python scripts that build and animate the scenes in Blender. Around the 55-second mark, look closely at the steam rising from the cup. It’s just two white curves. Every second, the script tilts them five degrees in opposite directions, then reverses the motion.

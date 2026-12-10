---
layout: post
title: I begin to make AI-Assisted Math Videos
date: 2026-12-10 00:00:00 +0800
description: How I used GPT-6-2-Sol and Manim to turn a LaTeX script about the abc conjecture into a short video.
tags: ai math manim
categories: blog
---

I made a short AI-assisted video in Chinese about the _abc conjecture_.

<figure class="mb-4">
  <a href="https://www.bilibili.com/video/BV1mrkfzqEjg/" aria-label="Watch the abc conjecture video on Bilibili">
    <img src="{{ '/assets/blog/abc-conjecture/cover.png' | relative_url }}" alt="" width="1920" height="1080" style="display: block; width: 100%; height: auto; border-radius: 0.5rem">
    <span class="d-block mt-2">Watch on Bilibili</span>
  </a>
  <figcaption>Chinese narration · 3:20</figcaption>
</figure>

## From LaTeX to animation

I used **GPT-6-2-Sol (medium reasoning effort)** throughout the project. I revised the script and the storyboard before moving on to animation.

<style>
  .abc-workflow {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 2rem;
    padding: 0;
    margin: 1.25rem 0 1.75rem;
    list-style: none;
  }
  .abc-workflow li {
    position: relative;
    padding: 1rem;
    border: 1px solid var(--global-divider-color);
    border-top: 0.2rem solid var(--global-theme-color);
    border-radius: 0.5rem;
  }
  .abc-workflow strong {
    display: block;
    margin-bottom: 0.25rem;
  }
  .abc-workflow-arrow {
    position: absolute;
    left: calc(100% + 0.4rem);
    top: 50%;
    transform: translateY(-50%);
    color: var(--global-theme-color);
    font-size: 1.25rem;
  }
  @media (max-width: 640px) {
    .abc-workflow {
      grid-template-columns: 1fr;
    }
    .abc-workflow-arrow {
      left: 50%;
      top: calc(100% + 0.2rem);
      transform: translateX(-50%) rotate(90deg);
    }
  }
</style>

<ol class="abc-workflow" aria-label="Video production workflow" role="list">
  <li>
    <strong>LaTeX script</strong>
    Generate the PDF and revise the script
    <span class="abc-workflow-arrow" aria-hidden="true">→</span>
  </li>
  <li>
    <strong>Markdown storyboard</strong>
    Plan the scenes and revise the storyboard
    <span class="abc-workflow-arrow" aria-hidden="true">→</span>
  </li>
  <li>
    <strong>Manim video</strong>
    Generate the animations with AI and render the video
  </li>
</ol>

1. First, generate and revise the LaTeX script. [PDF]({{ '/assets/blog/abc-conjecture/abc-conjecture-zh.pdf' | relative_url }}) · [LaTeX source]({{ '/assets/blog/abc-conjecture/abc-conjecture-zh.tex' | relative_url }})
2. Then, generate a Markdown storyboard from the script and revise it. [Markdown storyboard]({{ '/assets/blog/abc-conjecture/video-storyboard.md' | relative_url }})
3. Finally, use AI to turn the storyboard into Manim scenes, then render and assemble the video.

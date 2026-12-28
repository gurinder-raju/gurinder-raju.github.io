---
title: "Pièce Unique: Building a Watch with Claude"
date: 2026-12-28
description: "With increasingly capable models, ambition is rising in personal and passion projects too, not just professional ones."
image: ./piece-unique.jpg
imageAlt: "A gold watch with a white dial, black hands, and a red seconds hand, beside the words Pièce Unique, building a watch with claude."
---
## A Watch as Code

With increasingly capable models, ambition is rising in personal and passion projects too, not just professional ones. Daniela Amodei recently posted about Claude Opus designing and simulating a mechanical watch.[^amodei] Opus and Fable helped me build this one, and it's real, though the movement inside came pre-assembled. Thoroughly enjoyed building it. It's one of several things I've been building these past few months, but the only one I get to wear. The case is 569 lines of Python, with about 40 fit checks we run after every change. The design notes, version history, and some of the fit checks are on GitHub.[^repo]

## Integration Testing

The biggest difference from a pure software project was that final verification was blocked on me and a caliper. Every print, laser cut, and part order went out with requested dimensions, but each of these has an error margin of its own. Those margins stack up. Our fit checks in Python could only confirm that the design agreed with the numbers we gave it. Confirming that the real parts agreed too took measuring and test-fitting, and that's how we caught multiple mistakes, some our own and some not. Our own were bad assumptions. a/ The dial came back 0.2 mm too big because we had assumed laser cutting needed margin, when it didn't. b/ We assumed the length of the movement's stem, and the real one was too short to hold the crown. Others weren't ours. c/ A groove inside the printed crown came out almost 0.4 mm smaller than we drew it, so its waterproofing gasket didn't fit. Each mistake meant a revision or a workaround.

## Specs, Verification, and Loops

An agent working on the watch writes the code, runs the tests, and fixes what fails, but can't go any further. Verification was the biggest bottleneck, and designing faster wouldn't have helped. In its own strange way, this was a reaffirmation for me of the software development steps we talked about in a previous post.[^builder] Once creation gets fast, the work that matters moves to the spec before it and the verification after it. In this case, an unclear spec led to a dial that didn't fit and had to be altered, verification needed the physical parts and was blocked on my measurements, and creating the end-to-end loop wasn't feasible because verification couldn't be automated.

<figure class="video film">
<iframe src="https://www.youtube-nocookie.com/embed/UdddzjE9vAI" title="Video: Pièce Unique" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<figcaption class="meta"><a href="https://www.youtube.com/watch?v=UdddzjE9vAI">Watch on YouTube</a></figcaption>
</figure>

[^amodei]: Daniela Amodei: [Claude Opus 5.6 and Sonnet 5.6 are here!](https://www.linkedin.com/posts/daniela-amodei-790bb22a_claude-opus-56-and-sonnet-56-are-here-activity-7541572243764662272-r3P9) (LinkedIn, December 2026).

[^repo]: [watch-case on GitHub](https://github.com/gurinder-raju/workbench/tree/main/watch-case).

[^builder]: [The Builder Executive Is No Oxymoron](/posts/2026/the-builder-executive-is-no-oxymoron/) (November 2026).

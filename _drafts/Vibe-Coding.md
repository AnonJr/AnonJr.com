---
title: "Vibe Coding"
description: "Reflections on where the line is between assistance and just, like, 'vibes' man."
date: 2026-11-08 22:30:00
tags:
- Programming
- LLMs
repost: "" #"dev.to"
# last_modified_at:
---

I'm a long-time listener of [Daily Tech News Show][1] and there was a recent discussion around "AI" assisted coding, "vibe coding", and surrounding topics. It made me think a little about my [Council of LLMs][2] and some of the stuff I'd brushed lightly upon in there. This will be an expansion of an email I wrote in at the tail end of the discussions there. I'll save copy editing, Pangram, and that end of this cluster debate for it's own article.

And before we go any further: Remember, "AI" is an umbrella term and contains a wide variety of tools under it. I will work to be specific in what I am referring to along the way.

<!--more-->

{% include figure image_path="/assets/img/2026-11-08_Vibe-Coding.png" alt="Old Man Vibe Coding" caption="One of the alternate 'vibe coding' joke images from the Council article." %}

## The Spectrum

I forget who it was I heard describe the distinction this way, but it was a good one: "vibe coding" is more of a "put in the prompt and take the results relatively as-is" sort of thing, separate from using Codex or other models as an assist. I've been thinking about putting this as more of a spectrum thing, given that many coders who sneer at AI coding tools use IntelliSense and other tools that are technically also under the umbrella of "AI". Most of the discourse really feels like this:

{% include figure image_path="/assets/img/2026-11-08_Purist-to-Vibes-Spectrum_Lampoon.png" alt="Purist-to-Vibes Spectrum" caption="Ok, that's a little extreme. Mostly. Or is it?" %}

These days I find myself drifting between different points in the middle. I've been rejecting some of the "helpful recommendations" VS Code has been suggesting, and instead writing it out myself. I've also been leaning on the models more to write an automation script in PowerShell. My last major automation work was with VBScript when I worked at the hospital. It was a Windows shop so I didn't need to worry about portability; and we were often a version or two behind because a major vendor held us hostage to certain requirements via the support agreement. (There's a story there, but I'd be careful relating the details as I'd rather not get into legal trouble throwing the company under the bus like I want to.)

Anyway, the models are teaching me PowerShell as we go. It lets me learn the language, perform QC on the work, and make sure there's no odd stuff getting added that will make maintenance a nightmare. I'd love to do a discussion with Robb and Amos when it's done since it's for automating publishing. When it's done I want to be able to fire up the script, pick a project like "Publish AnonJr.com Post" and have it pull the draft from the folder, do the Git commit to put it in prod and copy the post to Substack as well. Likewise I'd like it to take stuff like a [Bible By Example](https://www.biblebyexample.com/) episode, and process the video file to get an MP3 with correct ID3 tags, generate a transcript with WhisperAI, upload the episode to RSS.com, Archive.org, YouTube, and put a post on the website, Substack, and Patreon. There are a few wrinkles with the last part, as I can't automate RSS.com until I can afford the top tier, and Substack doesn't have an official automation API - though there's an unofficial Python project that I'm willing to try for as long as it works.

---

[1]: https://dailytechnewsshow.com/
[2]: {% post_url 2026-08-21-Council-of-LLMs %}

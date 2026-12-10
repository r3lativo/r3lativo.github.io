---
layout: post
title: The Format Is the Message
date: 2026-04-12 10:00:00+0200
description: On the importance of register.
tags: [NLP, misinformation, LLMs]
categories: research
lang: en
---

In early 2024, a researcher[^researcher] uploaded two fake preprints to an academic repository under an alias. They described a fictional eye condition called bixonimania, attributed to a made-up researcher at a non-existent university. The papers explicitly said they were fake: one acknowledgements section thanked "Professor Sideshow Bob at Starfleet Academy", another stated outright that "this entire paper is made up". Within weeks, Copilot, Gemini, Perplexity, and ChatGPT were all describing bixonimania as a real disease.[^1] One of the fake papers was subsequently cited in a peer-reviewed journal article, which was later retracted.

It seems that what mattered was the format. The experiment was motivated by a research question: are AI Assistants backed by LLMs more likely to elaborate on misinformation when the source is formatted like a clinical document? The answer was yes, significantly so. The same claim portrayed as an academic abstract was treated as more credible than the same claim in a social media post.[^2] Thus, what persuaded the AI Assistant seemed to be the style, not the argument in itself.

{% include figure.liquid path="assets/img/blog/format-is-message/format-comparison.png" caption="The same claim in two formats. Left: a tweet. Right: the same text dressed as an academic abstract." class="img-fluid rounded" %}

Is this a quirk of language models? Framing theory has been making this point about humans for decades: the form in which information is presented shapes how it is received, independently of its content.[^3][^4] Academic formatting signals authority, peer review, institutional backing. That signal gets processed — by people and by models — before the content itself.

This case is particularly telling. A paper that announces its own falseness still got cited by a human researcher who, presumably, didn't read past the abstract.

What makes this a structural problem is how training data is assembled. Carlini _et al._ describe a class of attacks they call _frontrunning poisoning_: an attacker who knows when a dataset is being scraped (say, a Common Crawl snapshot) only needs to be present at that moment. The content gets reverted or corrected later, but the snapshot is static. The poisoned version persists in the training data indefinitely.[^5]

{% include figure.liquid path="assets/img/blog/format-is-message/poisoning-timeline.png" caption="Frontrunning poisoning in four steps." class="img-fluid rounded" %}

Academic preprint servers have the same property. Content is indexed quickly, corrections come slowly, and there is no mechanism to retroactively update a model's weights when a paper is retracted. The bixonimania preprints have been taken down, and so has the original post on Medium.[^1]

Format and register are not neutral containers for information, but are instead _part_ of the message, and they are perceived as vectors of trust, or at least they used to be. The novelty lies in the fact that we have built systems that ingest text at scale without the social context that usually makes us skeptical: knowing the author, recognising the journal, having a colleague vouch for the work.

### References

[^researcher]: Almira Osmanovic Thunström
[^1]: Stokel-Walker, C. (2026). Scientists invented a fake disease. AI told people it was real. _Nature_. <https://www.nature.com/articles/d41586-026-01100-y>
[^2]: Omar, M., et al. (2026). LLMs and medical misinformation. _Lancet Digital Health_, 8, 100949. <https://doi.org/10.1016/j.landig.2025.100949>
[^3]: Entman, R. M. (1993). Framing: Toward clarification of a fractured paradigm. _Journal of Communication_, 43(4), 51–58.
[^4]: Lakoff, G. (2004). _Don't Think of an Elephant! Know Your Values and Frame the Debate_. Chelsea Green Publishing.
[^5]: Carlini, N., Jagielski, M., Choquette-Choo, C. A., Paleka, D., Pearce, W., Anderson, H., Terzis, A., Thomas, K., & Tramèr, F. (2024). Poisoning web-scale training datasets is practical. _2024 IEEE Symposium on Security and Privacy (SP)_, 407–425. <https://doi.org/10.1109/SP54263.2024.00179>

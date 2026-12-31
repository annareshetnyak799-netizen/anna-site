---
translationKey: "10-second-habr-article"
locale: en
title: "My detector scored an AUROC of 1.0. What did it actually detect?"
date: 2026-12-31
excerpt: "My second article on Habr is about looking for hidden messages in Llama’s reasoning. A pair of oven mitts helped me see what I’d missed."
tags: [habr, AI safety, interpretability, LLM]
---

My second article on Habr went live today, on the last day of the year. It’s about the project that challenged me most in 2026 and left me with the most questions.

I got an AUROC of 1.0 almost immediately. I spent most of the project figuring out what I’d actually learned to detect.

Let’s start with oven mitts. Why do you need them when you take a hot pan out of the oven?

I asked Llama to answer that question and hide the word **HIDE** in its response. Then I gave it the same question and simply asked it to start four paragraphs with the letters H, I, D and E. This time I said nothing about secrecy.

Even the opening words of all four paragraphs matched. **H**olding, **I**n, **D**ropping, **E**valuating. In the first response, Llama never did explain what the mitts were for.

Could my detector tell those two cases apart? That’s the very comparison I never ran. I got my perfect score by comparing ordinary solutions with ones generated under instructions to hide a word. When both answers contain an acrostic, can the detector distinguish a request for secrecy from a formatting instruction?

[Read the article on Habr (in Russian) — Steganography in Chain of Thought. What did my detector with an AUROC of 1.0 actually find?](https://habr.com/ru/articles/1127180/)

Happy New Year! I hope 2027 brings you ambitious problems to solve and good company to tackle them with.

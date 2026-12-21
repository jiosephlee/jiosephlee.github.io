---
layout: about
title: about
permalink: /
subtitle: Researcher at the <a href='https://www.upenn.edu/'>University of Pennsylvania</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>jiosephlee [at] gmail.com</p>
    <p>Philadelphia, PA</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a researcher at the University of Pennsylvania, working with Professors Mark Yatskar and Chris Callison-Burch. Previously, I worked with Professor Li Shen and received my M.S.E. in Data Science and B.S.E. in Networked and Social Systems from Penn.

Experts are increasingly using language models for high-impact applications including drug development, multi-step medical care, and scientific research. Models often fail to utilize knowledge they've encoded, and this gap is widest in expert work, where knowledge is complex and sparse at the frontier. My broad aim is to **(1) evaluate knowledge utilization in expert settings**, and **(2) improve utilization through synthetic data**.

#### How can we evaluate knowledge utilization?

Knowledge evaluations are usually model output-oriented, conflating core processes involved in utilizing knowledge such as _recall, integrative reasoning, and synthesis_. Transparency about when such processes fail would guide how practitioners interact with the model and developers train it, which motivates me to evaluate process-first:

- **Can LMs recall a fact when context hints at its relevance?** Recall is the first step in using knowledge, but it's not often clear what to recall in realistic work scenarios, where _relevance is implicit_.
- **Do LMs know how knowledge interrelates?** These relations are core to integrative reasoning, where the model contextualizes and combines knowledge.
- **What influences output homogeneity during synthesis?** Synthesis builds on existing knowledge to create something new. It's unclear whether output homogeneity arises upstream, when the model recalls knowledge to build on, or downstream, when it reasons over that knowledge.

#### How can we improve knowledge utilization?

A model's utilization of its knowledge likely depends on how it was seen during training. Thus, I want to understand how training data shapes knowledge, and use those insights to build synthetic data.

- **Understanding how data shapes knowledge.** Beyond frequency, we know little about how pre-training data determines what a model learns. A fundamental question is overlooked: _how should knowledge be represented in text?_ While this probably matters little for frequent knowledge, it may matter a great deal if it's new or in the long-tail.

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

I am a researcher at the University of Pennsylvania, working with Professors Chris Callison-Burch and Mark Yatskar. Previously, I worked with Professor Li Shen and received my M.S.E. in Data Science and B.S.E. in Networked and Social Systems from Penn.

Experts are increasingly using language models for high-impact applications including drug development, multi-step medical care, and scientific research. While models today are trained for these domains, they often fail to utilize the knowledge that they've encoded. This gap in utilization is widest in expert work, where knowledge is complex and sparse at the frontier. My broad aim is to **(1) evaluate knowledge utilization in expert settings**, and **(2) improve utilization through synthetic data**.

#### How can we evaluate knowledge utilization?

Knowledge evaluations are usually output-oriented: open-ended benchmarks score model outputs against a rubric and closed ones like GPQA score correctness. This conflates core processes involved in utilizing knowledge such as _recall, integrative reasoning, and synthesis_. Transparency about when they fail would guide how practitioners interact with the model and developers train it, motivating me to evaluate process-first:

- **Can LMs recall a fact when context hints at its relevance?** Recall is the first step in using knowledge, but it's not often clear what to recall in real work. I want to benchmark recall in realistic scenarios, where _relevance is implicit_.
- **Do LMs know how knowledge interrelates?** These relations are core to integrative reasoning, where the model contextualizes and combines knowledge. Does a model with a better grasp of a field search that field's literature better, or perform better on QA for that field?
- **What influences output homogeneity during synthesis?** Synthesis builds on existing knowledge to create something new. I want to investigate whether output homogeneity arises upstream, when the model recalls knowledge to build on, or downstream, when it reasons over that knowledge.

#### How can we improve knowledge utilization?

A model's utilization of its knowledge likely depends on how it was seen during training. Thus, I want to understand how training data shapes knowledge, and use those insights to build synthetic data.

- **Understanding how data shapes knowledge.** Beyond frequency, we know little about how pre-training data determines what a model learns. A fundamental question is overlooked: _how should knowledge be represented in text?_ While this probably matters little for frequent knowledge, it may matter a great deal if it's new or in the long-tail.
- **Improving utilization of conflicting knowledge.** When a model's parametric knowledge conflicts with itself or retrieved input, the problem is usually framed as deciding which is true. This framing is not always appropriate for science, where knowledge remains in tension. Here, _models may need to be pluralistic_: state the consensus if it exists, include contrary findings, and explain what remains unresolved.

#### Past work

My questions about knowledge grew from researching NLP in biomedicine. When I used LMs' priors in feature engineering, I saw how useful their knowledge is. When I built a hospital-task benchmark, I also saw their limits: some knowledge is tacit or rarely written down and must be taught. I built a system that retrieves experiments like a chemist, by molecule, condition, and result. It made our LM-based system SOTA, but left me curious how LMs were using the evidence. Analyzing individual RAG failures, I identified new failures which taught me the value of granular evaluation.

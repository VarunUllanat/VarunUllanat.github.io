---
layout: about
title: about
permalink: /
subtitle: PhD student · EECS · Massachusetts Institute of Technology

profile:
  align: right
  image: head_shot.jpg
  image_circular: false # crops the image to make it circular

news: true # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

<div class="home-lede" markdown="1">

I am a PhD student in Electrical Engineering & Computer Science at **MIT** (since Fall 2025), advised by [Bonnie Berger](https://labberger.github.io/). I build machine learning methods for **protein structure and protein–protein interactions**, with a recent focus on antibody–antigen complexes.

Before the PhD, I was an AI/ML Engineer in [Informatics & Analytics at Dana-Farber Cancer Institute](https://informatics-analytics.dfci.harvard.edu), where I built and deployed models for clinical research. I was also a research assistant in the [Berger lab](https://labberger.github.io/) at MIT, where I started the protein language model [MINT](https://github.com/VarunUllanat/mint), and with [Marinka Zitnik](https://zitniklab.hms.harvard.edu) at Harvard. I hold an M.S. in Biomedical Informatics from [Harvard Medical School](https://dbmi.hms.harvard.edu) and a B.Tech in Biotechnology from [RVCE](https://www.rvce.edu.in), India.

</div>

<ul class="research-areas">
  <li>protein language models</li>
  <li>antibody–antigen structure</li>
  <li>protein–protein interactions</li>
  <li>structure prediction &amp; ranking</li>
  <li>biomedical AI</li>
</ul>

<h2 class="featured-heading">PhD research <span class="featured-sub">first-author work since Fall 2025</span></h2>

<div class="featured-work">
  <div class="fw-meta">Preprint · bioRxiv · Nov 2026</div>
  <div class="fw-title">Breadth over Depth: Predictor-Agnostic Consensus for Improved Antibody–Antigen Structure Prediction</div>
  <div class="fw-authors"><em>Varun Ullanat</em>, Abhinav Gupta, Ruijiang Li, Pep Amengual-Rigo, Norbert Furtmann, Bryan Bryson, Bonnie Berger</div>
  <div class="fw-summary">
    Antibody–antigen structure prediction usually means sampling one co-folding model many times and keeping the output it is most confident in.
    We take a few samples from each of <em>several</em> co-folders instead. <strong>AbPoolRank</strong> then picks the best pose from this mixed pool without using any model's own confidence scores: it scores how much poses agree with each other, how reproducible each model's poses are, and the geometry of the interface.
    It also works with new predictors without retraining.
  </div>
  <div class="fw-stats">
    <div><strong>58.0%</strong><span>medium-or-better Success@1 from a 15-structure, 5-predictor pool</span></div>
    <div><strong>26–52%</strong><span>best single predictor, each sampled 100×</span></div>
    <div><strong>3.3×</strong><span>less GPU time than 100× single-predictor sampling</span></div>
  </div>
  <div class="fw-links">
    <a href="http://biorxiv.org/lookup/doi/10.64898/2026.11.17.767212">bioRxiv</a>
    <a href="https://github.com/VarunUllanat/abpoolrank">code</a>
    <a href="https://varunullanat.github.io/publications/#ullanat2026breadth">abstract</a>
  </div>
</div>

<div class="featured-work">
  <div class="fw-meta">Nature Communications · 2026</div>
  <div class="fw-title">Learning the language of protein-protein interactions</div>
  <div class="fw-authors"><em>Varun Ullanat</em>, Bowen Jing, Samuel Sledzieski, Bonnie Berger</div>
  <div class="fw-summary">
    Protein language models are good at describing single proteins but have no built-in way to represent how proteins interact.
    <strong>MINT</strong> (Multimeric INteraction Transformer) is a protein language model that takes a <em>set</em> of interacting sequences as input. It is trained without labels on a large curated set of interactions from STRING.
    It beats existing protein language models on binding-affinity and mutational-effect prediction, and it outperforms specialized models on antibody–antigen and TCR–epitope tasks.
  </div>
  <div class="fw-links">
    <a href="https://www.nature.com/articles/s41467-025-67971-3">paper</a>
    <a href="https://github.com/VarunUllanat/mint">code</a>
    <a href="https://varunullanat.github.io/publications/#ullanat2026learning">abstract</a>
  </div>
</div>

{% if site.data.scholar %}

<p class="text-muted small">
  {{ site.data.scholar.papers_count }} publications · {{ site.data.scholar.citations }} citations · h-index {{ site.data.scholar.h_index }}
  (<a href="https://scholar.google.com/citations?user=SD_rCY8AAAAJ">Google Scholar</a>, synced {{ site.data.scholar.updated | date: '%b %Y' }})
</p>
{% endif %}

Outside research, I spent two years volunteering with [Make A Difference](https://makeadiff.in), a non-profit in India that works toward equitable outcomes for underprivileged children through education, mentorship, and support. In my free time I like traveling, hiking, and playing and watching soccer.

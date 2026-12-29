---
layout: academic
title: Research
permalink: /research/
---

**How much computation can we remove before a model changes its answer?** I study this question across AI systems, from the way a language model generates tokens to the circuits that store and process its weights.

A common thread is reuse. Reusing an attention ranking can save work. Reusing a corrupted cache entry can carry an error into later tokens. I design algorithms and hardware together to understand when reuse pays off and which computations need protection.

<section class="thread" id="systems">
  <h2>Topic 01</h2>
  <h3>Efficient AI Systems</h3>
  <p>Each new token asks the model to revisit much of the same context. What can we carry forward? My work explores reuse at three points in generation: selecting context, verifying drafts and predicting several tokens at once.</p>
  <ol class="road">
    <li><time datetime="2026-07">Jul 2026 · AAAI 2027</time><a href="/publications/#C25"><b>C25</b> Recall Before You Rank</a><span>Reuse a previous top-k selection when attention queries are similar.</span></li>
    <li><time datetime="2026-08">Aug 2026 · AAAI 2027</time><a href="/publications/#C23"><b>C23</b> Approximate Speculative Decoding</a><span>Explore how relaxing draft verification affects the cost of decoding.</span></li>
    <li><time datetime="2026-12">Dec 2026 · arXiv</time><a href="/publications/#P7"><b>P7</b> LoopFlash</a><span>Use a looped model’s own history to draft several tokens at a time.</span></li>
  </ol>
</section>
<section class="thread" id="architecture">
  <h2>Topic 02</h2>
  <h3>Computer Architecture</h3>
  <p>Computing where weights are stored reduces data movement, but the array still has to represent numbers and read out results. My work on compute-in-memory moves from choosing a network for the hardware to designing the interface itself.</p>
  <ol class="road">
    <li><time datetime="2022">2022 · ICSICT</time><a href="/publications/#C1"><b>C1</b> Hardware-aware search</a><span>Compare network designs under the constraints of in-memory computing.</span></li>
    <li><time datetime="2025">2025 · IEEE TCAD</time><a href="/publications/#J2"><b>J2</b> Asymmetric precision</a><span>Pair binary weights with multi-bit activations in CNN accelerators.</span></li>
    <li><time datetime="2027">2027 · ASP-DAC · Accepted</time><a href="/publications/#C28"><b>C28</b> NOVA-CIM</a><span>Design stochastic interfaces that tolerate noise and correlation in analog arrays.</span></li>
  </ol>
</section>
<section class="thread" id="reliability">
  <h2>Topic 03</h2>
  <h3>Reliable AI</h3>
  <p>When a device introduces an error, where does it matter most? I study how to train models for noisy hardware, which states to protect during inference and whether hardware errors change a language model’s reasoning.</p>
  <ol class="road">
    <li><time datetime="2025">2025 · DATE</time><a href="/publications/#C13"><b>C13</b> Noise-aware distillation</a><span>Train vision transformers to tolerate noise in resistive memory.</span></li>
    <li><time datetime="2026-07">Jul 2026 · arXiv</time><a href="/publications/#P5"><b>P5</b> Guard-of-Sink</a><span>Protect the KV-cache entries most vulnerable to analog noise during generation.</span></li>
    <li><time datetime="2027">2027 · COLM · Accepted</time><a href="/publications/#C30"><b>C30</b> Can We Trust LLMs on Memristors?</a><span>Test how device imperfections affect the ability to reason through a problem.</span></li>
  </ol>
</section>

[All publications →](/publications/)

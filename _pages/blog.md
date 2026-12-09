---
layout: home-subpage
permalink: /blog/
title: Blog
title_zh: 博客
description: Technical notes and essays on generative models and representation learning.
nav: true
nav_order: 4
---

<div class="blog-list">
  <article class="blog-card">
    <p class="blog-meta-line">
      <span data-lang="en">December 2026 · Generative Models</span>
      <span data-lang="zh" hidden>2026 年 12 月 · 生成模型</span>
    </p>
    <h2>
      <a href="{{ '/the-art-of-matching/' | relative_url }}">
        <span data-lang="en">The Art of Matching: Beyond Score and Flow</span>
        <span data-lang="zh" hidden>匹配的艺术：不止于得分与流</span>
      </a>
    </h2>
    <p data-lang="en">Beyond scores and velocity fields, any posterior expectation of a tractable conditional target can be learned directly with conditional MSE—unifying denoising score matching, flow matching, bridge matching, density ratio estimation, divergence matching, and soft value functions.</p>
    <p data-lang="zh" hidden>除了得分函数和速度场，任意可计算条件目标的后验期望都可以直接通过条件均方误差匹配得到——将去噪得分匹配、流匹配、桥匹配、时间得分（似然比估计）、散度估计与软价值函数纳入同一框架。</p>
    <a class="blog-read-more" href="{{ '/the-art-of-matching/' | relative_url }}">
      <span data-lang="en">Read post →</span>
      <span data-lang="zh" hidden>阅读全文 →</span>
    </a>
  </article>
</div>

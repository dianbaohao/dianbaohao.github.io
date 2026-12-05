---
layout: default
title: 使用教程
description: Telegram 账号使用实操：接码号怎么用、登录后必做的设置步骤。
keywords: Telegram使用教程,纸飞机教程,TG使用教程,Telegram接码号,Telegram登录设置
permalink: /categories/use-guide/
---

<section class="page-hero">
  <p class="hero-kicker">分类</p>
  <h1>使用教程</h1>
  <p>Telegram 账号使用实操：接码号怎么用、登录后必做的设置步骤。</p>
</section>

<div class="post-list">
  {% assign cat_posts = site.posts | where: "category", "使用教程" %}
  {% for post in cat_posts %}
  <article class="post-row">
    <a href="{{ post.url }}" class="row-img placeholder" aria-hidden="true">
      {% case post.category %}
      {% when '使用教程' %}📖{% when '账号选购' %}🔑{% when '常见问题' %}❓{% else %}🚀{% endcase %}
    </a>
    <div class="row-body">
      <div class="row-meta">
        <time>{{ post.date | date: '%Y-%m-%d' }}</time>
        <span class="cat-tag">{{ post.category }}</span>
      </div>
      <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
      <p>{{ post.description }}</p>
    </div>
  </article>
  {% endfor %}
</div>

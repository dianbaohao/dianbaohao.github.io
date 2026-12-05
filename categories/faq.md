---
layout: default
title: 常见问题
description: Telegram 账号购买与使用的高频问题：价格、发货、封号、密码找回。
keywords: Telegram常见问题,Telegram账号FAQ,纸飞机FAQ,TG账号问题
permalink: /categories/faq/
---

<section class="page-hero">
  <p class="hero-kicker">分类</p>
  <h1>常见问题</h1>
  <p>Telegram 账号购买与使用的高频问题：价格、发货、封号、密码找回。</p>
</section>

<div class="post-list">
  {% assign cat_posts = site.posts | where: "category", "常见问题" %}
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

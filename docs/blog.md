---
layout: default
title: Blog
description: Writing by Pastor Soto on production data systems, healthcare data, metadata, and AI engineering — learning in public.
---

# Blog

Writing on production data systems, healthcare data, and AI engineering. Most pieces live on [Substack](https://pastorsoto.substack.com); this page is the index.

## Start here

- [Healthcare data modeling](https://pastorsoto.substack.com/p/healthcare-data-modeling)
- [Learning Data Modeling in the Age of AI](https://pastorsoto.substack.com/p/learning-data-modeling-in-the-age)
- [Metadata is all you need](https://pastorsoto.substack.com/p/metadata-is-all-you-need)
- [The unfair advantage of metadata strategy in business](https://pastorsoto.substack.com/p/the-unfair-advantage-of-metadata)
- [AI in Healthcare? Where and how?](https://pastorsoto.substack.com/p/ai-in-healthcare-where-and-how)

## All posts

<table class="post-table">
  <tbody>
    {% assign all_posts = site.external_posts | sort: 'date' | reverse %}
    {% for post in all_posts %}
    <tr>
      <td class="post-date">{{ post.date | date: "%b %d, %Y" }}</td>
      <td class="post-title"><a href="{{ post.external_url }}" target="_blank" rel="noopener">{{ post.title }}</a></td>
    </tr>
    {% endfor %}
    {% for post in site.posts %}
    <tr>
      <td class="post-date">{{ post.date | date: "%b %d, %Y" }}</td>
      <td class="post-title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></td>
    </tr>
    {% endfor %}
  </tbody>
</table>

## Videos

- [Talk — How InternVL3.5 Decouples Vision and Language for Efficiency](https://www.youtube.com/watch?v=zk0Xpf2SHPU&t) — 60 min
- [Podcast — From Medicine to Machine Learning: How Public Learning Turned into a Career](https://www.youtube.com/watch?v=5km62e4nDaw&t) — 61 min

<style>
.post-table { width: 100%; border-collapse: collapse; margin-bottom: 2rem; }
.post-table td { padding: 1rem 0; border-bottom: 1px solid var(--border); vertical-align: top; }
.post-date { font-family: var(--font-mono); font-size: 0.8rem; color: var(--text-muted); width: 110px; white-space: nowrap; }
.post-title a { color: var(--text); text-decoration: none; }
.post-title a:hover { text-decoration: underline; }
</style>

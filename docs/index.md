---
layout: default
title: Home
description: Pastor Soto is a physician turned data engineer building production data systems and event pipelines, writing about healthcare data and learning in public.
---

<div class="home-container">
  <div class="profile-section">
    <img src="images/profile_pic.png" alt="Pastor Soto" class="profile-image">
  </div>
  <div class="content-section">
    <h1>Pastor Soto</h1>
    <p class="tagline">Data Engineer. Production data systems · Event pipelines · Healthcare data</p>
    <p class="intro-text">
      I'm a physician turned data engineer based in Mérida, Venezuela. I build production data systems — event pipelines, reliable ingestion, and the data foundations teams can actually trust — and I write about healthcare data and learning in public.
    </p>
    <p class="intro-text">
      My path runs from clinical medicine to data engineering, which is why I care about the same thing in both: decisions are only as good as the data underneath them.
    </p>
    <p class="connect-row">
      <a href="https://www.linkedin.com/in/pastorsoto/" target="_blank" rel="noopener">LinkedIn</a> ·
      <a href="https://github.com/sotoblanco" target="_blank" rel="noopener">GitHub</a> ·
      <a href="https://pastorsoto.substack.com" target="_blank" rel="noopener">Substack</a>
    </p>
  </div>
</div>

<div class="section">
  <h2>Start here</h2>
  <ul class="proof-list">
    <li><a href="https://www.youtube.com/watch?v=5km62e4nDaw&t" target="_blank" rel="noopener">Podcast — From Medicine to Machine Learning: How Public Learning Turned into a Career</a> <span class="muted">(61 min)</span></li>
    <li><a href="https://pastorsoto.substack.com/p/healthcare-data-modeling" target="_blank" rel="noopener">Healthcare data modeling</a></li>
    <li><a href="https://pastorsoto.substack.com/p/learning-data-modeling-in-the-age" target="_blank" rel="noopener">Learning Data Modeling in the Age of AI</a></li>
    <li><a href="https://pastorsoto.substack.com/p/metadata-is-all-you-need" target="_blank" rel="noopener">Metadata is all you need</a></li>
    <li><a href="https://pastorsoto.substack.com/p/the-unfair-advantage-of-metadata" target="_blank" rel="noopener">The unfair advantage of metadata strategy in business</a></li>
    <li><a href="https://pastorsoto.substack.com/p/ai-in-healthcare-where-and-how" target="_blank" rel="noopener">AI in Healthcare? Where and how?</a></li>
  </ul>
</div>

<div class="section">
  <h2>Focus areas</h2>
  <ul class="proof-list">
    <li><strong>Production event pipelines</strong> — designing ingestion that stays correct under load, schema change and replay.</li>
    <li><strong>Healthcare data</strong> — modeling clinical data so it keeps its meaning: provenance, definitions, workflow.</li>
    <li><strong>AI systems in production</strong> — evaluation and reliability, from first principles.</li>
  </ul>
</div>

<div class="content-table-section">
  <h2>The Engineering Log</h2>
  <div class="table-container">
    <table class="content-table">
      <tbody>
        {% assign all_content = site.external_posts | sort: 'date' | reverse %}
        {% for item in all_content limit: 12 %}
        <tr>
          <td class="date-cell">{{ item.date | date: "%b %Y" }}</td>
          <td class="title-cell">
            <a href="{{ item.external_url }}" target="_blank" rel="noopener" class="external-link">{{ item.title }} <span class="link-arrow">↗</span></a>
          </td>
        </tr>
        {% endfor %}
      </tbody>
    </table>
  </div>
  <div class="table-footer">
    <a href="{{ '/blog' | relative_url }}" class="view-all-link">Blog</a>
    <span class="separator">•</span>
    <a href="{{ '/notes' | relative_url }}" class="view-all-link">Notes</a>
    <span class="separator">•</span>
    <a href="https://pastorsoto.substack.com" target="_blank" rel="noopener" class="view-all-link">Subscribe on Substack</a>
  </div>
</div>

<style>
.home-container { display: flex; flex-direction: column; gap: 1rem; margin: 0 auto 3rem; }
.profile-section { margin-bottom: 1rem; }
.profile-image { width: 80px; height: 80px; border-radius: 50%; object-fit: cover; filter: grayscale(100%); transition: filter 0.3s ease; }
.profile-image:hover { filter: grayscale(0%); }
.content-section h1 { font-size: 2.2rem; line-height: 1.1; margin-bottom: 0.5rem; }
.tagline { font-family: var(--font-mono); font-size: 0.85rem; color: var(--text-muted); margin-bottom: 1.5rem; }
.intro-text { font-size: 1.1rem; color: var(--text); max-width: 650px; }
.connect-row { font-size: 0.95rem; }
.connect-row a { color: var(--text); }
.section { margin-top: 3rem; }
.section h2, .content-table-section h2 { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-muted); margin-bottom: 1.5rem; border-bottom: 1px solid var(--border); padding-bottom: 0.5rem; }
.proof-list { list-style: none; }
.proof-list li { padding: 0.6rem 0; border-bottom: 1px solid var(--border); }
.proof-list a { color: var(--text); text-decoration: none; }
.proof-list a:hover { text-decoration: underline; }
.muted { color: var(--text-muted); font-size: 0.85rem; }
.content-table-section { margin-top: 3rem; }
.content-table { width: 100%; border-collapse: collapse; }
.content-table td { padding: 1rem 0; border-bottom: 1px solid var(--border); }
.date-cell { font-family: var(--font-mono); font-size: 0.75rem; color: var(--text-muted); width: 100px; }
.title-cell a { font-size: 0.95rem; color: var(--text); text-decoration: none; }
.title-cell a:hover { text-decoration: underline; }
.link-arrow { font-size: 0.7rem; margin-left: 4px; }
.table-footer { margin-top: 2rem; display: flex; gap: 1rem; font-size: 0.8rem; flex-wrap: wrap; }
.view-all-link { color: var(--text-muted); text-decoration: none; }
.view-all-link:hover { color: var(--text); text-decoration: underline; }
@media (max-width: 768px) { .content-section h1 { font-size: 1.8rem; } }
</style>

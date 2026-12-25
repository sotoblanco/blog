---
layout: default
title: Notes
description: Technical notes and notebooks by Pastor Soto on data engineering, machine learning, and AI systems.
---

# Notes

Technical notes and notebooks on data engineering, machine learning, and AI systems.

## Notes on this site

- [Data Pipeline Design]({{ '/notes/data-engineering/data-pipeline-design' | relative_url }}) — Data Engineering
- [Docker Best Practices]({{ '/notes/data-engineering/docker-best-practices' | relative_url }}) — Data Engineering
- [Machine Learning Fundamentals]({{ '/notes/machine-learning-engineer/machine-learning-fundamentals' | relative_url }}) — ML Engineering
- [Prompt Engineering]({{ '/notes/prompt-engineering/' | relative_url }}) — AI Engineer

## Notebooks

<table class="note-table">
  <tbody>
    {% for note in site.external_notes %}
    <tr>
      <td class="note-category">{{ note.category }}</td>
      <td class="note-title"><a href="{{ note.external_url }}" target="_blank" rel="noopener">{{ note.title }}</a></td>
    </tr>
    {% endfor %}
  </tbody>
</table>

<style>
.note-table { width: 100%; border-collapse: collapse; margin-bottom: 2rem; }
.note-table td { padding: 1rem 0; border-bottom: 1px solid var(--border); vertical-align: top; }
.note-category { font-size: 0.85rem; color: var(--text-muted); width: 160px; }
.note-title a { color: var(--text); text-decoration: none; }
.note-title a:hover { text-decoration: underline; }
</style>

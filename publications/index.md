---
layout: subpage
title: Publications
---

<div class="pub-header-row">
  <h2>Publications.</h2>
  <span class="pub-note"><sup>*</sup> Equal contribution, <sup>†</sup> Corresponding author</span>
  <a href="/" class="pub-back-link">[Back to Bio]</a>
</div>

<ol class="publication-list">
{% for item in site.data.publication_list %}
  <li>
    {{ item.authors }} ({{ item.year }})
    <span class="pub-title">{{ item.title }}</span>
    <strong><em>{{ item.venue }}</em> {{ item.note }}</strong>
  </li>
{% endfor %}
</ol>

## Selected Publications

* The following entries are placeholder-only and are intended to demonstrate the final homepage layout.

<p class="section-link">
  <a href="/publications/" class="view-all-link">[View All Publications]</a>
</p>

{% for item in site.data.publications %}
<div class="entry">
  <div class="entry-thumb">
    <img src="{{ item.image | relative_url }}" alt="{{ item.title }}">
  </div>
  <div class="entry-body">
    <div class="entry-meta">{{ item.venue }} · {{ item.year }}</div>
    <div class="entry-title">{{ item.title }}</div>
    <div class="entry-authors">{{ item.authors }}</div>
    <div class="entry-summary">{{ item.summary }}</div>
    <div class="entry-links">
      <a href="{{ item.pdf }}">PDF</a>
      <a href="{{ item.code }}">Code</a>
      <a href="{{ item.project }}">Project</a>
    </div>
  </div>
</div>
{% endfor %}

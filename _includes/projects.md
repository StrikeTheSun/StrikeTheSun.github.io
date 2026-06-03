## Projects

{% for item in site.data.projects %}
<div class="entry">
  <div class="entry-thumb">
    <img src="{{ item.image | relative_url }}" alt="{{ item.name }}">
  </div>
  <div class="entry-body">
    <div class="entry-meta">{{ item.period }}</div>
    <div class="entry-title">{{ item.name }}</div>
    <div class="entry-summary">{{ item.description }}</div>
    <div class="entry-links">
      <a href="{{ item.link }}">Repository</a>
    </div>
  </div>
</div>
{% endfor %}

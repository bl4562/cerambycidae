---
layout: default
---

# 中国天牛科昆虫物种数据库

欢迎来到我的天牛名录！目前收录的物种如下：

<div class="species-list">
  {% for sp in site.species %}
    <div style="border: 1px solid #ddd; padding: 15px; margin-bottom: 10px; border-radius: 8px; background-color: #fafafa;">
      <h3 style="margin-top: 0;"><a href="{{ sp.url | relative_url }}" style="text-decoration: none; color: #2e7d32;">{{ sp.title }}</a></h3>
      <p style="margin-bottom: 0; color: #555;"><em>{{ sp.scientific_name }}</em> {{ sp.author_year }}</p>
    </div>
  {% endfor %}
</div>

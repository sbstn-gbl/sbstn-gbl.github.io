---
layout: page
title: Cycling
lead: "Some of my favourite rides in the Alps."
---

{% assign photos = site.data.cycling.photos %}
<ul class="gallery">
{% if photos and photos.size > 0 %}
  {% for p in photos %}
  <li><figure><img src="{{ '/assets/img/cycling/web/' | append: p.file | relative_url }}" alt="{{ p.caption }}" loading="lazy">{% if p.caption %}<figcaption>{{ p.caption }}</figcaption>{% endif %}</figure></li>
  {% endfor %}
{% else %}
  {% for i in (1..6) %}<li><div class="gallery__placeholder">Photo coming soon</div></li>{% endfor %}
{% endif %}
</ul>

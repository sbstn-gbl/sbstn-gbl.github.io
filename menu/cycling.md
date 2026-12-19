---
layout: page
title: Cycling
lead: "Some of my favourite rides in the Alps."
wide: true
---

{% assign photos = site.data.cycling.photos %}
<ul class="mosaic">
{% for p in photos %}
  {% assign ratio = p.w | times: 1.0 | divided_by: p.h %}
  {% capture label %}{{ p.caption }}{% if p.elevation %} · {{ p.elevation | divided_by: 1000 }},{{ p.elevation | modulo: 1000 | prepend: '00' | slice: -3, 3 }} m{% endif %}{% endcapture %}
  <li style="flex-grow: {{ ratio | times: 100 | round }}; flex-basis: {{ ratio | times: 200 | round }}px">
    <a href="{{ '/assets/img/cycling/web/' | append: p.file | relative_url }}" data-caption="{{ label | strip | escape }}">
      <i style="padding-bottom: {{ 100.0 | divided_by: ratio | round: 3 }}%"></i>
      <img src="{{ '/assets/img/cycling/thumb/' | append: p.file | relative_url }}" alt="{{ p.caption | escape }}" loading="lazy">
      <span class="mosaic__label">{{ p.caption }}{% if p.elevation %} <span class="mosaic__elev">· {{ p.elevation | divided_by: 1000 }},{{ p.elevation | modulo: 1000 | prepend: '00' | slice: -3, 3 }}&nbsp;m</span>{% endif %}</span>
    </a>
  </li>
{% endfor %}
  <li class="mosaic__filler" aria-hidden="true"></li>
</ul>

<dialog class="lightbox" aria-label="Photo">
  <button class="lightbox__close" type="button" aria-label="Close">×</button>
  <button class="lightbox__nav lightbox__prev" type="button" aria-label="Previous photo">‹</button>
  <figure><img alt=""><figcaption></figcaption></figure>
  <button class="lightbox__nav lightbox__next" type="button" aria-label="Next photo">›</button>
</dialog>

<script>
(function () {
  var links = Array.prototype.slice.call(document.querySelectorAll('.mosaic a'));
  var box = document.querySelector('.lightbox');
  if (!box || !box.showModal) return;
  var img = box.querySelector('img'), cap = box.querySelector('figcaption'), i = 0;
  function show(n) {
    i = (n + links.length) % links.length;
    img.src = links[i].href;
    img.alt = links[i].querySelector('img').alt;
    cap.textContent = links[i].getAttribute('data-caption');
  }
  links.forEach(function (a, n) {
    a.addEventListener('click', function (e) { e.preventDefault(); show(n); box.showModal(); });
  });
  box.querySelector('.lightbox__close').addEventListener('click', function () { box.close(); });
  box.querySelector('.lightbox__prev').addEventListener('click', function () { show(i - 1); });
  box.querySelector('.lightbox__next').addEventListener('click', function () { show(i + 1); });
  box.addEventListener('click', function (e) { if (e.target === box) box.close(); });
  document.addEventListener('keydown', function (e) {
    if (!box.open) return;
    if (e.key === 'ArrowLeft') show(i - 1);
    if (e.key === 'ArrowRight') show(i + 1);
  });
})();
</script>

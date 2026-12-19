---
layout: page
permalink: /lab/pictures/
title: Lab pictures
nav: false
sitemap: false
noindex: true
images:
  spotlight: true
---

{% comment %}
  Unlisted: reachable only by its URL (nav: false keeps it out of the menu and the
  ⌘K search, sitemap: false out of sitemap.xml, noindex: true out of search engines).
  The photos and their captions live in _data/gallery.yml, in the order shown.
  Clicking a photo opens it full size (Spotlight), with arrows to step through.
{% endcomment %}

<div class="gallery spotlight-group">
  {% for photo in site.data.gallery %}
    <a class="spotlight gallery-item" href="{{ photo.file | relative_url }}" data-description="{{ photo.caption | escape }}">
      {% include figure.liquid path=photo.file alt=photo.alt caption=photo.caption class="rounded z-depth-1" sizes="(min-width: 992px) 300px, (min-width: 576px) 45vw, 95vw" %}
    </a>
  {% endfor %}
</div>

---
layout: page
permalink: /lab/fellowships/
title: Postdoctoral fellowships
nav: false # unlisted: reachable from the lab hub (/lab/) or by its URL
sitemap: false # keep it out of sitemap.xml
noindex: true # and ask search engines not to index it
---

{% comment %}
  Linked from the lab hub. The list lives in _data/fellowships.yml (edited by hand
  in this repo only; its header explains the fields). A deadline_date in the past
  greys its row out.
{% endcomment %}

{% assign today = site.time | date: "%Y%m%d" | plus: 0 %}

{% if site.data.fellowships.size > 0 %}
<table class="hub-table">
  <tbody>
    {% for f in site.data.fellowships %}
    {% assign due = f.deadline_date | date: "%Y%m%d" | plus: 0 %}
    <tr{% if due > 0 and due < today %} class="hub-passed"{% endif %}>
      <td class="hub-name">
        {% if f.link %}<a href="{{ f.link }}">{{ f.name }}</a>{% else %}{{ f.name }}{% endif %}
        {% if f.funder or f.duration %}<span class="hub-sub">{{ f.funder }}{% if f.funder and f.duration %} · {% endif %}{{ f.duration }}</span>{% endif %}
        {% if f.notes %}<span class="hub-sub">{{ f.notes }}</span>{% endif %}
      </td>
      <td class="hub-deadline">
        {{ f.deadline }}
        {% if due > 0 and due < today %}<span class="hub-sub">deadline passed</span>{% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>
{% else %}
<p>Nothing listed yet.</p>
{% endif %}

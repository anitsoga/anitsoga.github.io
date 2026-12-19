---
layout: page
permalink: /lab/conferences/
title: Conference deadlines and templates
nav: false # unlisted: reachable from the lab hub (/lab/) or by its URL
sitemap: false # keep it out of sitemap.xml
noindex: true # and ask search engines not to index it
---

{% comment %}
  Linked from the lab hub. The list lives in _data/conferences.yml (edited by hand
  in this repo only; its header explains the fields). Each row shows the deadline
  and, under it, the template links. A deadline_date in the past greys its row out.
{% endcomment %}

{% assign today = site.time | date: "%Y%m%d" | plus: 0 %}

{% if site.data.conferences.size > 0 %}
<table class="hub-table">
  <tbody>
    {% for c in site.data.conferences %}
    {% assign due = c.deadline_date | date: "%Y%m%d" | plus: 0 %}
    <tr{% if due > 0 and due < today %} class="hub-passed"{% endif %}>
      <td class="hub-name">
        {% if c.link %}<a href="{{ c.link }}">{{ c.name }}</a>{% else %}{{ c.name }}{% endif %}
        {% if c.dates or c.location %}<span class="hub-sub">{{ c.dates }}{% if c.dates and c.location %} · {% endif %}{{ c.location }}</span>{% endif %}
        {% if c.notes %}<span class="hub-sub">{{ c.notes }}</span>{% endif %}
      </td>
      <td class="hub-deadline">
        {{ c.deadline }}
        {% if due > 0 and due < today %}<span class="hub-sub">deadline passed</span>{% endif %}
        {% for t in c.templates %}<span class="hub-template"><a href="{{ t.link }}">{{ t.name }}</a></span>{% endfor %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>
{% else %}
<p>Nothing listed yet.</p>
{% endif %}

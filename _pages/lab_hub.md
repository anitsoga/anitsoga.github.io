---
layout: page
permalink: /lab/
title: Lab hub
description: Lab meetings, starting at Gatsby, lab pictures, fellowships and conferences
nav: false # unlisted: reachable only by knowing the URL
sitemap: false # keep it out of sitemap.xml
noindex: true # and ask search engines not to index it
---

{% comment %}
  The lab's one internal page. The next meeting comes from _data/lab_meetings.yml
  (generated from the lab-meeting sheet); the fellowships and conferences come from
  _data/fellowships.yml and _data/conferences.yml, which are edited by hand in this
  repo only. A deadline_date in the past greys its row out.
{% endcomment %}

{% assign today = site.time | date: "%Y%m%d" | plus: 0 %}
{% assign upcoming = site.data.lab_meetings | where_exp: "m", "m.cancelled == false" | where_exp: "m", "m.ymd >= today" %}
{% assign next = upcoming | first %}

<h2 class="people-section">Lab meetings</h2>

<p>
  {% if next %}
  Next: <strong>{{ next.who }}</strong>{% if next.topic != "" %}, {{ next.topic }}{% endif %},
  on {{ next.weekday }} {{ next.display }} at {{ next.time }}.
  {% else %}
  No meetings are scheduled at the moment.
  {% endif %}
</p>

<ul class="hub-links">
  <li><a href="{{ '/meetings/' | relative_url }}">Full schedule</a></li>
  <li><a href="https://docs.google.com/spreadsheets/d/1eFwE60c2c8yb65StrekVcHklJR5QyfKbMxsZOxgz4FI/edit?gid=1417679845#gid=1417679845">Schedule sheet</a>, to change your title or swap a date</li>
  <li><a href="https://calendar.google.com/calendar/r?cid=ZjVjOTQ4OGY3NjliMzEzODVhNDczOTk5OTliZjdhMzQ1ODQ0NzE2NzRmMzNiYzgyMzg2YzQ3NDI0MTFiZTlkZEBncm91cC5jYWxlbmRhci5nb29nbGUuY29t">Add the lab calendar to Google Calendar</a></li>
</ul>

<h2 class="people-section">Starting at Gatsby</h2>

<ul class="hub-links">
  <li><a href="{{ '/startatgatsby/' | relative_url }}">Start your life at Gatsby</a></li>
</ul>

<h2 class="people-section">Lab pictures</h2>

<ul class="hub-links">
  <li><a href="{{ '/lab/pictures/' | relative_url }}">Lab pictures</a></li>
</ul>

<h2 class="people-section">Postdoctoral fellowships</h2>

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

<h2 class="people-section">Conferences</h2>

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
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>
{% else %}
<p>Nothing listed yet.</p>
{% endif %}

<style>
  .hub-links {
    margin-bottom: 2.5rem;
  }
  .hub-table {
    width: 100%;
    margin-bottom: 2.5rem;
    border-collapse: collapse;
  }
  .hub-table td {
    padding: 0.55rem 0;
    border-bottom: 1px solid var(--global-divider-color);
    vertical-align: baseline;
  }
  .hub-name {
    font-weight: 500;
    padding-right: 1.5rem !important;
  }
  .hub-deadline {
    width: 14rem;
    color: var(--global-text-color-light);
  }
  .hub-sub {
    display: block;
    font-weight: 400;
    font-size: 0.9rem;
    color: var(--global-text-color-light);
  }
  .hub-passed .hub-name,
  .hub-passed .hub-deadline {
    opacity: 0.55;
  }
  @media (max-width: 576px) {
    .hub-deadline {
      width: 9rem;
    }
  }
</style>

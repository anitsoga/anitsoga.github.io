---
layout: page
permalink: /lab/
title: Lab hub # browser tab only: hide_header keeps it off the page
hide_header: true
nav: false # unlisted: reachable only by knowing the URL
sitemap: false # keep it out of sitemap.xml
noindex: true # and ask search engines not to index it
---

{% comment %}
  The lab's one internal page. The next meeting comes from _data/lab_meetings.yml
  (generated from the lab-meeting sheet). Fellowships (under Starting at Gatsby),
  conference deadlines and templates, and lab pictures each have their own
  unlisted page under /lab/, linked from here.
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
  <li><a href="{{ '/lab/fellowships/' | relative_url }}">Postdoctoral fellowships</a></li>
</ul>

<h2 class="people-section">Conference deadlines and templates</h2>

<ul class="hub-links">
  <li><a href="{{ '/lab/conferences/' | relative_url }}">Conference deadlines and templates</a></li>
</ul>

<h2 class="people-section">Lab pictures</h2>

<ul class="hub-links">
  <li><a href="{{ '/lab/pictures/' | relative_url }}">Lab pictures</a></li>
</ul>

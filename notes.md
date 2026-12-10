---
layout: page
title: Notes
permalink: /notes/
hide_title: true
---

{%- comment -%}
  Lists every page with layout: notes, in the order of the 60-hour plan.
  The pages are made by build_notes.py in the course folder.
{%- endcomment -%}
{%- assign notes = site.pages | where: "layout", "notes" | sort: "hour" -%}

{% if notes.size == 0 %}
<p>Lecture notes will be posted here after each class.</p>
{% else %}
<ol class="notes-index" markdown="0">
  {%- for n in notes %}
  <li class="notes-index__item">
    <span class="notes-index__hour">H{% if n.hour < 10 %}0{% endif %}{{ n.hour }}</span>
    <a class="notes-index__title" href="{{ n.url | relative_url }}">{{ n.title }}</a>
    <span class="notes-index__date">{{ n.date_text }}</span>
  </li>
  {%- endfor %}
</ol>
{% endif %}

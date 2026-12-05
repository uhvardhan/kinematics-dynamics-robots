---
layout: page
title: Schedule
permalink: /schedule/
hide_title: true
wide: true
---

{%- comment -%}
  One row per session, grouped by week: the Week cell spans that week's sessions.
  Rows come from _data/schedule.yml. There is no key under the table.

  Date shows the week's dates, spanning its rows, until a session in that week
  has a date of its own. From then on each row of that week shows its own date.

  A week with neither dates nor sessions is a slot still waiting to be filled in,
  so it is left out. Until at least one week has something, the page says so
  instead of printing an empty table.

  Cells that would print an em dash carry .is-empty, so the phone layout, which
  stacks each session as a block, can leave them out.

  On phones the Unit cell reads "Unit III". A Unit value that is a word, such as
  "Review", carries .t-unit--word so it prints without that prefix.
{%- endcomment -%}
{%- assign weeks = "" | split: "" -%}
{%- for w in site.data.schedule -%}
  {%- if w.sessions and w.sessions.size > 0 -%}{%- assign weeks = weeks | push: w -%}
  {%- elsif w.dates and w.dates.size > 0 -%}{%- assign weeks = weeks | push: w -%}
  {%- endif -%}
{%- endfor -%}
{%- capture dash -%}<span class="t-mono">—</span>{%- endcapture -%}

{% if weeks.size == 0 %}
<p class="narrow">The week-by-week schedule will be posted before classes begin.</p>
{% else %}
<div class="table-scroll" markdown="0">
<table class="schedule">
  <thead>
    <tr>
      <th class="t-week">Week</th>
      <th class="t-date">Date</th>
      <th class="t-topic">Topic</th>
      <th class="t-notes">Lecture Notes</th>
    </tr>
  </thead>
  <tbody>
  {%- for w in weeks %}
    {%- assign span = 1 -%}
    {%- if w.sessions and w.sessions.size > 0 -%}{%- assign span = w.sessions.size -%}{%- endif -%}
    {%- assign session_dates = false -%}
    {%- for s in w.sessions -%}
      {%- if s.date and s.date != "" -%}{%- assign session_dates = true -%}{%- endif -%}
    {%- endfor -%}
    {%- capture week_cells -%}
      <td class="t-week" rowspan="{{ span }}"><span class="t-week__num">{{ w.week }}</span></td>
      {%- unless session_dates -%}
        {%- if w.dates and w.dates.size > 0 %}
      <td class="t-date t-date--week" rowspan="{{ span }}"><ul class="bare">{% for d in w.dates %}<li>{{ d }}</li>{% endfor %}</ul></td>
        {%- else %}
      <td class="t-date t-date--week is-empty" rowspan="{{ span }}">{{ dash }}</td>
        {%- endif -%}
      {%- endunless -%}
    {%- endcapture -%}
    {%- if w.sessions and w.sessions.size > 0 -%}
    {%- for s in w.sessions -%}
    {%- capture row_class -%}{% if forloop.first %}is-week-start{% endif %}{% if forloop.last %} is-week-end{% endif %}{%- endcapture -%}
    {%- assign row_class = row_class | strip %}
    <tr{% if row_class != "" %} class="{{ row_class }}"{% endif %}>
      {%- if forloop.first %}
      {{ week_cells }}
      {%- endif -%}
      {%- if session_dates -%}
        {%- if s.date and s.date != "" %}
      <td class="t-date">{{ s.date }}</td>
        {%- else %}
      <td class="t-date is-empty">{{ dash }}</td>
        {%- endif -%}
      {%- endif %}
      {%- if s.topic and s.topic != "" %}
      <td class="t-topic">{{ s.topic }}</td>
      {%- else %}
      <td class="t-topic is-empty">{{ dash }}</td>
      {%- endif %}
      {%- if s.notes and s.notes.size > 0 %}
      <td class="t-notes" data-label="Lecture Notes"><ul class="bare">{% for f in s.notes %}<li><a href="{{ f.url | relative_url }}">{{ f.name }}</a></li>{% endfor %}</ul></td>
      {%- else %}
      <td class="t-notes is-empty">{{ dash }}</td>
      {%- endif -%}
    </tr>
    {%- endfor -%}
    {%- else %}
    <tr class="is-week-start is-week-end">
      {{ week_cells }}
      <td class="t-topic is-empty">{{ dash }}</td>
      <td class="t-notes is-empty">{{ dash }}</td>
    </tr>
    {%- endif -%}
  {%- endfor %}
  </tbody>
</table>
</div>
{% endif %}

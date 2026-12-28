---
layout: default
title: Free Society
---

A backup of the [Free Society](https://peacefulrevolutionary.substack.com/) blog by The Peaceful Revolutionary.

- [Zines of the article series](https://anardocs.github.io/AnarDistro/) to read or print
- [Source on GitHub](https://github.com/AnarDocs/Free-Society)

{% assign articles = site.pages | where_exp: "p", "p.path contains 'markdown/'" | sort: "path" | reverse %}

## All articles ({{ articles | size }})

<ul class="post-list">
{% for a in articles %}
  <li>
    <span class="post-meta">{{ a.date }}</span>
    <h3><a href="{{ a.url | relative_url }}">{{ a.title }}</a></h3>
    {% if a.subtitle %}<p>{{ a.subtitle }}</p>{% endif %}
  </li>
{% endfor %}
</ul>

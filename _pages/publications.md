---
layout: archive
title: "Publications"
description: "Research articles and preprints by Ruiyu Zhang and co-authors, with abstracts, citations, and links to the original papers."
permalink: /publications/
author_profile: true
---

<p class="publications-intro">Browse research articles and preprints. Select a title to read its abstract and find the original paper.</p>
{% if site.author.googlescholar %}<p>Also available on <a href="{{ site.author.googlescholar }}">Google Scholar</a>.</p>{% endif %}
<div class="publication-list">
{% for post in site.publications reversed %}
  <article class="publication-list__item">
    <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
    <p class="publication-list__authors">{{ post.authors | join: ", " | escape }}</p>
    <p class="publication-list__source">{% if post.date %}{{ post.date | date: "%Y" }}{% endif %}{% if post.venue %} · <em>{{ post.venue | escape }}</em>{% endif %}</p>
    {% if post.excerpt %}<p>{{ post.excerpt | strip_html }}</p>{% endif %}
    <div class="publication-list__actions"><a href="{{ post.url | relative_url }}">Read abstract →</a> {% include publication_cite_controls.html publication=post %}</div>
  </article>
{% endfor %}
</div>

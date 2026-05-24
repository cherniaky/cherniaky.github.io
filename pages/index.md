---
title: Yurii Cherniak
image: /assets/og-image.png
layout: page
url: /
---

This page is intentionally empty.

Add a short bio here.

<div class="related-posts">
  <ul>
    {% for post in site.posts %}{% if post.featured %}
    <li>
       <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
    {% endif %}{% endfor %}
  </ul>
</div>

<a href="/blog">View all</a> {{ site.posts | size }} posts or [subscribe](/subscribe).

{% include footer.html %}

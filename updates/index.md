---
title: Updates
description: News about new releases and projects, and how to get notified.
---

# Updates

## Get notified

* **RSS:** subscribe to the [feed]({{ '/feed.xml' | relative_url }}) in any feed reader.
* **Planned projects:** open the [site repository](https://github.com/coreydwillis/coreydwillis.github.io), choose **Watch**, then **Custom**, and tick **Issues**. Each planned game has a roadmap issue.
* **One project:** each project repository has its own releases. Choose **Watch**, **Custom**, **Releases** there.
* **Everything:** [follow me on GitHub](https://github.com/coreydwillis).

## Posts

<ul class="post-list">
{% for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><small>{{ post.date | date: "%b %-d, %Y" }}</small></li>
{% endfor %}
</ul>

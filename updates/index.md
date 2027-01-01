---
title: Updates
description: News about new releases and projects, and how to get notified.
---

# Updates

## Get notified

* **Site news:** subscribe to the [site feed]({{ '/feed.xml' | relative_url }}) for posts, such as a planned project becoming ready to try.
* **Project releases:** each project below has its own release feed.
* **Planned projects:** open the [site repository](https://github.com/coreydwillis/coreydwillis.github.io), choose **Watch**, then **Custom**, and tick **Issues**. Each planned game has a roadmap issue.
* **Everything:** [follow me on GitHub](https://github.com/coreydwillis).
* **Personal blog:** read more posts and notes at [coreywillis.com]({{ site.personal_site }}).

## Release feeds

New versions of the projects people actually download. Add any feed to your reader, or open the releases page and use **Watch**, **Custom**, **Releases**.

| Project | Feed | Releases |
|---------|------|----------|
| Dark Corners of the Earth Launcher | [RSS](https://github.com/coreydwillis/DCotE-Launcher/releases.atom) | [Releases](https://github.com/coreydwillis/DCotE-Launcher/releases) |
| DCoTE Mod Studio | [RSS](https://github.com/coreydwillis/DCoTE-mods/releases.atom) | [Releases](https://github.com/coreydwillis/DCoTE-mods/releases) |
| Brain Tumbler | [RSS](https://github.com/coreydwillis/brain-tumbler/releases.atom) | [Releases](https://github.com/coreydwillis/brain-tumbler/releases) |
| Nebula | [RSS](https://github.com/coreydwillis/nebula-gog/releases.atom) | [Releases](https://github.com/coreydwillis/nebula-gog/releases) |
| resolve-aac-linux | [RSS](https://github.com/coreydwillis/resolve-aac-linux/releases.atom) | [Releases](https://github.com/coreydwillis/resolve-aac-linux/releases) |
| Hyperbolic Warper | [RSS](https://github.com/coreydwillis/hyperbolic-warper/releases.atom) | [Releases](https://github.com/coreydwillis/hyperbolic-warper/releases) |

Background projects such as PsyNet Server, DCoTE Recomp and the shared libraries are left out on purpose. Launcher releases already cover them.

## Posts

<ul class="post-list">
{% for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><small>{{ post.date | date: "%b %-d, %Y" }}</small></li>
{% endfor %}
</ul>

---
title: Home
description: A portfolio of useful tools and game preservation projects for the creative, gaming, and Linux community.
---

<div class="hero">
  <span class="hero-badge">Creative / Gaming / Linux</span>
  <h1>Corey Willis</h1>
  <p class="hero-lead">
    A portfolio of useful tools and game preservation projects I have created for the creative, gaming, and Linux community. For articles and everyday notes, visit my <a href="{{ site.personal_site }}" target="_blank" rel="noopener">personal blog at coreywillis.com</a>.
  </p>
  <div class="hero-actions">
    <a class="btn btn-primary" href="{{ '/preservation/' | relative_url }}">Game Preservation</a>
    <a class="btn btn-secondary" href="{{ '/tools/' | relative_url }}">Tools</a>
    <a class="btn btn-secondary" href="{{ '/updates/' | relative_url }}">Updates</a>
    <a class="btn btn-secondary" href="{{ site.personal_site }}" target="_blank" rel="noopener">Personal Blog</a>
  </div>
</div>

## Featured

<div class="card-grid">
  <a class="card" href="https://github.com/coreydwillis/DCotE-Launcher">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/dcote-launcher.svg' | relative_url }}" alt="">
      <h3>Dark Corners of the Earth Launcher</h3>
    </div>
    <p>Fixes, mod packs, and online multiplayer for Call of Cthulhu: Dark Corners of the Earth on Windows, macOS, and Linux.</p>
    <span class="card-dest">GitHub &rarr;</span>
  </a>
  <a class="card" href="https://coreydwillis.github.io/brain-tumbler/">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/brain-tumbler.svg' | relative_url }}" alt="">
      <h3>Brain Tumbler</h3>
    </div>
    <p>Launcher and online multiplayer for the original Psychonauts on Windows, macOS, Linux, and Steam Deck.</p>
    <span class="card-dest">Website &rarr;</span>
  </a>
  <a class="card" href="https://coreydwillis.github.io/DCoTE-mods/">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/dcote-mods.svg' | relative_url }}" alt="">
      <h3>DCoTE Mod Studio</h3>
    </div>
    <p>Edit levels, scripts, textures, and sounds for Dark Corners of the Earth, and share mod packs.</p>
    <span class="card-dest">Website &rarr;</span>
  </a>
  <a class="card" href="https://coreydwillis.github.io/nebula-gog/">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/nebula.svg' | relative_url }}" alt="">
      <h3>Nebula</h3>
    </div>
    <p>A GOG library app for Linux and Steam Deck.</p>
    <span class="card-dest">Website &rarr;</span>
  </a>
</div>

## Coming next

| Game | Status | Plan |
|------|--------|------|
{% for item in site.data.planned %}| {% if item.url %}[{{ item.game }}]({{ item.url }}){% else %}{{ item.game }}{% endif %} | <span class="status wip">{{ item.status }}</span> | {{ item.short_plan }} |
{% endfor %}

More on the [Game Preservation page]({{ '/preservation/#planned' | relative_url }}).

## Follow along

Subscribe to [site news]({{ '/feed.xml' | relative_url }}), pick a release feed for the projects you use on the [Updates page]({{ '/updates/' | relative_url }}), or read my personal blog at [coreywillis.com]({{ site.personal_site }}).

---
title: Game Preservation
description: Launchers, fixes, mod tools, multiplayer, and decompilation projects that keep older PC games playable.
---

# Game Preservation

Projects that keep older PC games running on modern systems. None of them include game files. You need your own legal copy of each game.

## Call of Cthulhu: Dark Corners of the Earth <span class="status live">Available</span>

<div class="card-grid">
  <a class="card" href="https://github.com/coreydwillis/DCotE-Launcher">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/dcote-launcher.svg' | relative_url }}" alt="">
      <h3>Dark Corners of the Earth Launcher</h3>
    </div>
    <p>Settings, fixes, mod packs, controller support, and online multiplayer for Windows, macOS, and Linux.</p>
    <span class="card-dest">GitHub &rarr;</span>
  </a>
  <a class="card" href="https://coreydwillis.github.io/DCotE-Recomp/">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/dcote-recomp.png' | relative_url }}" alt="">
      <h3>DCoTE Recomp</h3>
    </div>
    <p>The game running natively on macOS and Linux. A fork of Alyx-ML's recompilation.</p>
    <span class="card-dest">Website &rarr;</span>
  </a>
  <a class="card" href="https://coreydwillis.github.io/DCoTE-mods/">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/dcote-mods.svg' | relative_url }}" alt="">
      <h3>DCoTE Mod Studio</h3>
    </div>
    <p>Level, script, texture, sound, and text editing, plus shareable mod packs.</p>
    <span class="card-dest">Website &rarr;</span>
  </a>
  <a class="card" href="https://github.com/coreydwillis/psynet-server">
    <h3>PsyNet Server</h3>
    <p>The room list, relay, and STUN server behind online play.</p>
    <span class="card-dest">GitHub &rarr;</span>
  </a>
</div>

Running it on Linux or Steam Deck: [setup guide]({{ site.linux_site }}/games/dark-corners-of-the-earth.html).

## Psychonauts <span class="status live">Available</span>

<div class="card-grid">
  <a class="card" href="https://coreydwillis.github.io/brain-tumbler/">
    <div class="card-head">
      <img class="card-icon" src="{{ '/assets/img/brain-tumbler.svg' | relative_url }}" alt="">
      <h3>Brain Tumbler</h3>
    </div>
    <p>Launcher and online multiplayer for the original Psychonauts (2005) on Windows, macOS, Linux, and Steam Deck.</p>
    <span class="card-dest">Website &rarr;</span>
  </a>
  <a class="card" href="https://github.com/coreydwillis/psychonauts-decomp">
    <h3>psychonauts-decomp</h3>
    <p>My fork of DrDecki's Psychonauts decompilation project.</p>
    <span class="card-dest">GitHub &rarr;</span>
  </a>
</div>

## Planned {#planned}

| Game | Status | Plan |
|------|--------|------|
{% for item in site.data.planned %}| {% if item.url %}[{{ item.game }}]({{ item.url }}){% else %}{{ item.game }}{% endif %} | <span class="status wip">{{ item.status }}</span> | {{ item.plan }} |
{% endfor %}

Progress is tracked in the [roadmap issues](https://github.com/coreydwillis/coreydwillis.github.io/issues?q=is%3Aissue+label%3Aroadmap). When a project is ready to try, I post it on the [Updates page]({{ '/updates/' | relative_url }}).

---
layout: story
---

{% capture about %}{% include about.md %}{% endcapture %}
{% capture contact %}{% include contact.md %}{% endcapture %}

<section id="projects" class="panel">
  <div class="filters">
    <button class="pill active" data-filter="all">All</button>
    <button class="pill" data-filter="research">Research</button>
    <button class="pill" data-filter="webapp">Web Apps</button>
    <button class="pill" data-filter="code">Code</button>
    <button class="pill" data-filter="maps">Maps</button>
  </div>
  <div class="grid">
    {% for p in site.data.projects %}
    <a class="tile" href="{{ p.link | relative_url }}" data-cat="{{ p.category }}" target="_blank" rel="noopener">
      <img src="{{ p.image | relative_url }}" alt="{{ p.title }}" loading="lazy">
      <div class="tile-info"><h3>{{ p.title }}</h3><span>{{ p.year }} · {{ p.course }}</span></div>
    </a>
  {% endfor %}
  </div>
</section>

<section id="about"    class="panel" hidden>{{ about | markdownify }}</section>
<section id="contact"  class="panel" hidden>{{ contact | markdownify }}</section>

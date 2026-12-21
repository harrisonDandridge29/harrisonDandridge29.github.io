---
layout: story
hero_image: /assets/img/hero.jpg
---

{% capture about %}{% include about.md %}{% endcapture %}
{% capture projects %}{% include projects.md %}{% endcapture %}
{% capture contact %}{% include contact.md %}{% endcapture %}

<section id="about"    class="panel">{{ about | markdownify }}</section>
<section id="projects" class="panel" hidden>{{ projects | markdownify }}</section>
<section id="contact"  class="panel" hidden>{{ contact | markdownify }}</section>

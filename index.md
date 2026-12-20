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

# 👋 Welcome

Hey, I’m Harrison, a Professional Science Master’s student in Geospatial Data Science at Temple University with a BA in Geography and Urban Studies.

Use the links below to explore:

- [More about Me](about.md)
- [Projects I've Worked on](projects.md)
- [Contact information](contact.md)
<!-- [Web Mapping and GIS](WebMappingAndGIS.md) commented out for porftolio use -->

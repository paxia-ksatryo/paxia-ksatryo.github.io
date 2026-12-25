---
layout: about
title: about
permalink: /
subtitle: #<a href='https://en.pronouns.page/no-pronouns'>(--/they)</a>.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>RTG DYNAMICS (Hertie School and Humboldt Universität zu Berlin)</p>
    <p>Luisenstraße 56</p>
    <p>10117 Berlin, Germany</p>

selected_papers: false # publications + working papers are rendered as anchored sections in the body below
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

Greetings! I'm a Doctoral candidate at the [Research Training Group DYNAMICS](https://www.sowi.hu-berlin.de/en/dynamics), jointly organized by the [Hertie School](https://www.hertie-school.org/) and the [Humboldt-Universität zu Berlin](https://www.hu-berlin.de/en). I am also affiliated to the [Centre for International Security](https://www.hertie-school.org/en/international-security/) at the Hertie School. My research examines the recruitment of entertainers into politics for elite survival. I focus on the institutionalization of entertainers because the media we consume is an overlooked but key pathway to political influence. To answer these questions, I mainly apply computational methods and build multi-stage pipelines using audiovisual data. I am informed by the literature on authoritarian practices, and study them in democratic and non-democratic contexts.

Before starting my PhD, I earned my MPP at the Hertie School and completed my BA at Sciences Po Paris, Campus du Havre. I use no pronouns (just my name) and they/them. If you need some pointers on how to address me, 

You can find me online on [LinkedIn](https://www.linkedin.com/in/paxiaksatryo/) and [Email](mailto:ksatryo@hertie-school.org). I'm glad you're here; if you want to chat, please feel free to reach out! 

<!-- Anchored sections: linked from the navbar via _pages/publications.md and _pages/working_papers.md -->

## publications {#publications}

<div class="publications">
{% bibliography --group_by none %}
</div>

## working papers {#working-papers}

<!-- Entries live in _bibliography/working_papers.bib; co-author links come from _data/coauthors.yml -->
<div class="publications">
{% bibliography --file working_papers --group_by none %}
</div>

<!-- Moves the social icons from the bottom of the page to just under the address (profile.more_info).
     Without JavaScript they simply stay at the bottom. Styling: "Social icons moved" in assets/css/main.scss -->
<script>
  document.addEventListener("DOMContentLoaded", function () {
    var icons = document.querySelector(".social .contact-icons");
    var info = document.querySelector(".profile .more-info");
    if (!icons || !info) return;
    var box = document.createElement("div");
    box.className = "social";
    box.appendChild(icons);
    info.insertAdjacentElement("afterend", box);
  });
</script>

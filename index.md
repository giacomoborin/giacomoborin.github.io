---
layout: default
title: Home
---

# GIACOMO BORIN
{: .profile-name }
*// ˈdʒaːkomo boˈrin //* 

/ <span id="theme-choices"><span data-prefix></span><button type="button" class="text-toggle" data-theme-choice="dark">dark-theme</button><span data-separator> / </span><button type="button" class="text-toggle" data-theme-choice="vaporwave">?</button><span data-suffix></span></span> / <button type="button" class="text-toggle" id="expand-all" aria-expanded="false" aria-controls="contact-data biography portrait funding projects pubs talks teach service">expand all</button> / <button type="button" class="text-toggle" id="collapse-all" aria-expanded="false" aria-controls="contact-data biography portrait funding projects pubs talks teach service">collapse all</button> / [full CV](/cv/) /

<nav id="profile-menu" aria-label="Profile information">
<strong>
/  <button type="button" class="text-toggle" aria-expanded="true" aria-controls="contact-data">data</button> / <button type="button" class="text-toggle" id="bio-toggle" aria-expanded="false" aria-controls="biography">bio</button> / <button type="button" class="text-toggle" aria-expanded="false" aria-controls="portrait">photo</button> / <button type="button" class="text-toggle" aria-expanded="false" aria-controls="funding">funding & awards</button> /
</strong>
</nav>


<div id="biography" hidden markdown="1">

Hello, I'm Giacomo.  
I am a pre-doctoral researcher at [IBM Research Zurich](https://research.ibm.com/labs/zurich) within the Foundations of 
Cryptography group, under the supervision of [Luca De Feo](https://defeo.lu/). 
I am pursuing a Ph.D. at the University of Zurich in the [Applied Algebra group](https://www.math.uzh.ch/aa/home),
supervised by [Joachim Rosenthal](https://user.math.uzh.ch/rosenthal/).

My main research goal is the analysis of the security of cryptographic schemes using isogenies between (supersingular) elliptic curves, so-called *isogeny-based cryptography*.
My interests also include the broader context of post-quantum cryptography and
the design of multiparty protocols, like threshold signatures.
The projects I am involved in can be found below.

</div>

<div id="portrait" hidden>


  <a href="{{ '/images/foto_uzh.jpeg' | relative_url }}" data-vaporwave="{{ '/images/foto_uzh_vaporwave.png' | relative_url }}" aria-label="Open full-size portrait of Giacomo Borin">
    <img src="{{ '/images/foto_uzh.jpeg' | relative_url }}" alt="Giacomo Borin" width="160" loading="lazy">
  </a>
</div>

<div id="funding" hidden>
{% include funding-and-awards.html %}
</div>

<div id="contact-data" markdown="1">

- email: `crypto at gbor dot in`;
- github: [@giacomoborin](https://github.com/giacomoborin);
- orcid: [0009-0001-7311-3802](https://orcid.org/0009-0001-7311-3802);
- stats: [Google scholar](https://scholar.google.com/citations?user=nuCtgRYAAAAJ&hl=en) and [BDLP](https://dblp.org/pid/348/5395.html).

</div>


**Disclaimer**: _opinions are my own_.

<nav id="section-menu" aria-label="Homepage sections">
<strong>
  / <button type="button" class="section-button" aria-controls="projects">📂 Projects</button> / <button type="button" class="section-button" aria-controls="pubs">📝 Publications</button> / <button type="button" class="section-button" aria-controls="talks">🗣️ Talks</button> / <button type="button" class="section-button" aria-controls="teach">📚 Teaching</button> / <button type="button" class="section-button" aria-controls="service">📌 Service</button> /
</strong>
</nav>

<section id="projects" markdown="1">

{% assign types = "pq,mptc,thesis,other" | split: "," %}
{% for type in types %}
  {% assign entries = site.portfolio | where: "type", type %}
  {% if entries.size == 0 %}{% continue %}{% endif %}
  {% if type == "pq" or type == "mptc" %}
    {% assign entries = entries | sort: "order" %}
    {% if type == "pq" %}
<h2>// <a href="https://csrc.nist.gov/projects/pqc-dig-sig/standardization/call-for-proposals">NIST PQ signature call</a></h2>
    {% else %}
<h2>// <a href="https://csrc.nist.gov/projects/threshold-cryptography/tcall-1">NIST MPTC call</a></h2>
    {% endif %}
  {% else %}
    {% assign entries = entries | sort: "date" | reverse %}
    {% if type == "thesis" %}
<h3>// Thesis</h3>
    {% else %}
<h3 id="portfolio">// past projects</h3>
    {% endif %}
  {% endif %}

<ul>
  {% for project in entries %}
    <li>
      {% if project.main %}
        <strong>{{ project.title | escape }}</strong> {{ project.summary | escape }}
        {% if project.website %}[<a href="{{ project.website | escape }}">website</a>]{% endif %}
      {% else %}
        {{ project.title | escape }}: {{ project.excerpt }}.
        [<a href="{{ project.url | relative_url }}">more</a>]
      {% endif %}
      {% assign preview = project.preview | strip %}
      {% if preview != empty %}[<a href="{{ preview | escape }}">preview</a>]{% endif %}
    </li>
  {% endfor %}
</ul>
{% endfor %}

</section>

<section id="pubs" markdown="1">

<h2>// Publications </h2>
{% assign publications = site.publications | sort: "date" | reverse %}
{% assign groups = "published,preprint" | split: "," %}
{% for group in groups %}
  {% capture rows %}
    {% for pub in publications %}
      {% if pub.public == false %}{% continue %}{% endif %}
      {% if group == "preprint" and pub.preprint != true %}{% continue %}{% endif %}
      {% if group == "published" and pub.preprint == true %}{% continue %}{% endif %}
<li>
  <strong>{{ pub.title }}</strong><br>
  <em>{{ pub.authors }}</em><br>
  {% if pub.toappear == true %}to appear at {% endif %}<strong class="publication-venue">{{ pub.venue | strip_html }}</strong>
  {% if pub.paperurl %}[<a href="{{ pub.paperurl | escape }}">paper</a>]{% endif %}
  {% if pub.code %}[<a href="{{ pub.code | escape }}">code</a>]{% endif %}
  {% if pub.doi %}[<a href="{{ pub.doi | escape }}">doi</a>]{% endif %}
  {% if pub.slides %}[<a href="{{ pub.slides | escape }}">slides</a>]{% endif %}
  {% if pub.talk %}[<a href="{{ pub.talk | escape }}">talk</a>]{% endif %}
  {% if pub.award %}<br>({{ pub.award }}){% endif %}
</li>
    {% endfor %}
  {% endcapture %}
  {% assign rows = rows | strip %}
  {% if rows == empty %}{% continue %}{% endif %}
  {% if group == "preprint" %}
<h3 id="preprints">/// Preprints</h3>
  {% endif %}
<ol reversed class="cv-publications">
{{ rows }}
</ol>
{% endfor %}

</section>

<section id="talks" markdown="1">

## // Talks

{% include talks.html %}


</section>

<section id="teach" markdown="1">

## // Teaching

{% include teaching.html %}

</section>

<section id="service" markdown="1">

## // Service

{% for category in site.data.service %}
<h3>{{ category[0] | escape }}</h3>
<ul>
  {% for entry in category[1] %}
  <li><strong>{{ entry.name | escape }}</strong>{% if entry.source %} · {{ entry.source | escape }}{% endif %}{% if entry.location %} · {{ entry.location | escape }}{% endif %}{% if entry.url %} [<a href="{{ entry.url | escape }}">url</a>]{% endif %}</li>
  {% endfor %}
</ul>
{% endfor %}

</section>

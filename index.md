---
layout: default
title: Home
---

# GIACOMO BORIN
*/ˈdʒaːkomo boˈrin/*

**/ <button type="button" class="text-toggle" id="theme-toggle">dark</button> / <button type="button" class="text-toggle" aria-expanded="true" aria-controls="contact-data">data</button> / <button type="button" class="text-toggle" id="bio-toggle" aria-expanded="false" aria-controls="biography">bio</button> / <button type="button" class="text-toggle" aria-expanded="false" aria-controls="portrait">photo</button> / [full CV](/cv/) / <button type="button" class="text-toggle" id="expand-all" aria-expanded="false" aria-controls="contact-data biography portrait projects pubs talks teach">expand all</button> /**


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
  <a href="{{ '/images/foto_uzh.jpeg' | relative_url }}" aria-label="Open full-size portrait of Giacomo Borin">
    <img src="{{ '/images/foto_uzh.jpeg' | relative_url }}" alt="Giacomo Borin" width="160" loading="lazy">
  </a>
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
  / <button type="button" class="section-button" aria-controls="projects">📍 Projects</button> / <button type="button" class="section-button" aria-controls="pubs">📝 Publications</button> / <button type="button" class="section-button" aria-controls="talks">🙊 Talks</button> / <button type="button" class="section-button" aria-controls="teach">📚 Teaching</button> /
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
<h3 id="portfolio">// smaller projects</h3>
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
<ol>
  {% assign pubs = site.publications | sort: "date" | reverse %}
  {% assign count = 0 %}
  {% for pub in pubs %}
    {% unless pub.public == false or pub.preprint == true %}
        {% assign count = count | plus: 1 %}
    {% endunless %}
  {% endfor %}
  {% for pub in pubs %}
    {% unless pub.public == false or pub.preprint == true %}
    <li value="{{ count }}">
      <strong>{{ pub.title }}</strong>, 
      {{ pub.authors }}, 
      <i> {{ pub.venue }}</i>.
      {% if pub.award %}
      <br>
      ({{ pub.award }})
      {% endif %}
      {% if pub.paperurl %}
         [<a href="{{ pub.paperurl }}">paper</a>]
      {% endif %}
      {% if pub.code %}
         [<a href="{{ pub.code }}">code</a>]
      {% endif %}
      <!-- [<a href="{{ pub.url }}">more</a>] -->
      {% assign count = count | minus: 1 %}
    </li>
    {% endunless %}
  {% endfor %}
</ol>

{% assign preprints = site.publications | sort: "date" | reverse %}
{% assign preprint_count = 0 %}
{% for pub in preprints %}
  {% if pub.preprint == true %}
    {% unless pub.public == false %}
      {% assign preprint_count = preprint_count | plus: 1 %}
    {% endunless %}
  {% endif %}
{% endfor %}
{% if preprint_count > 0 %}

### /// Preprints

<ol>
  {% for pub in preprints %}
    {% if pub.preprint == true %}
      {% unless pub.public == false %}
    <li value="{{ preprint_count }}">
      <strong>{{ pub.title }}</strong>, 
      {{ pub.authors }}, 
      {% if pub.paperurl %}
         [<a href="{{ pub.paperurl }}">paper</a>]
      {% endif %}
      {% if pub.code %}
         [<a href="{{ pub.code }}">code</a>]
      {% endif %}
      <!-- [<a href="{{ pub.url }}">more</a>] -->
      {% assign preprint_count = preprint_count | minus: 1 %}
    </li>
      {% endunless %}
    {% endif %}
  {% endfor %}
</ol>
{% endif %}

</section>

<section id="talks" markdown="1">

## // Talks

<ul>
  {% assign talks = site.talks | sort: "date" | reverse %}
  {% for pub in talks %}
      {% unless pub.publish == false %}
        <li>
          {{ pub.date | date: "%Y-%m" }}:
          {{ pub.title }}, 
          <i> {{ pub.venue }}</i>.
          {% if pub.link %}
             [<a href="{{ pub.link }}">url</a>]
          {% endif %}
          {% if pub.slides %}
             [<a href="{{ pub.slides }}">slides</a>]
          {% endif %}
          {% if pub.more == true %}
             [<a href="{{ pub.url }}">more</a>]
          {% endif %}
        </li>
      {% endunless %}
  {% endfor %}
</ul>


</section>

<section id="teach" markdown="1">

## // Teaching

<ul>
  {% assign lect = site.teaching | sort: "date" | reverse %}
  {% for pub in lect %}
    <li>
      {{ pub.year }}:
      {{ pub.title }}, 
      <i> {{ pub.venue }}</i>.
      {% if pub.link %}
         [<a href="{{ pub.link }}">url</a>],
      {% endif %}
      [<a href="{{ pub.url }}">more</a>]
    </li>
  {% endfor %}
</ul>

</section>

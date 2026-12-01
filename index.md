---
layout: default
title: Home
---

# GIACOMO BORIN

**/ <button type="button" class="text-toggle" id="theme-toggle">dark</button> / <button type="button" class="text-toggle" id="bio-toggle" aria-expanded="false" aria-controls="biography">bio</button> / photo / data /**

**/ˈdʒaːkomo boˈrin/**

<div id="biography" hidden markdown="1">

Hello, I'm Giacomo. I enjoy Algebra and Cryptograph. Currently, I am pursuing a 
Ph.D. at the University of Zurich in the [Applied Algebra group](https://www.math.uzh.ch/aa/home), while also 
working as a Pre Doc researcher at [IBM Research Zurich](https://research.ibm.com/labs/zurich) within the Foundations of 
Cryptography group, under the supervision of [Luca De Feo](https://defeo.lu/).

My mathematical pursuits primarily revolve around isogenies and isomorphism 
problems associated with coding theory. The objective of my research is to 
leverage these mathematical tools to establish innovative functionalities for 
cryptographic schemes, mainly threshold systems, based on quantum-resistant 
assumptions. 

</div>

<!-- data -->
- email: `crypto at gbor dot in`;
- github: [@giacomoborin](https://github.com/giacomoborin);
- orcid: [0009-0001-7311-3802](https://orcid.org/0009-0001-7311-3802);


**/ [publications](#pubs) / [talks](#talks) / [teaching records](#teach) / [full CV](/cv/) / [portfolio](#portfolio) /**

**Discalimer**: _opinions are my own_.

<a id="pubs"></a>
## 📝 PUBLICATIONS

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

<a id="preprints"></a>
### Preprints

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

<a id="talks"></a>
## 🙊 TALKS (selected)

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


<a id="teach"></a>
## 📚 TEACHING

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

<a id="portfolio"></a>
## 📍 PORTFOLIO

<ul>
  {% assign lect = site.portfolio | sort: "date" | reverse %}
  {% for pub in lect %}
    <li>
      {{ pub.title }}:
      {{ pub.excerpt }}.
      [<a href="{{ pub.url }}">more</a>]
    </li>
  {% endfor %}
</ul>




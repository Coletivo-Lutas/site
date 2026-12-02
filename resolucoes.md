---
layout: page
title: "Resoluções"
permalink: /resolucoes/
---

Teses, cartas de princípios e resoluções aprovadas nas instâncias do **Coletivo Lutas**.

{% assign docs_ordenados = site.documentos | sort: "date" | reverse %}
<ul class="lista-publicacoes">
  {% for doc in docs_ordenados %}
    <li>
      <small>{{ doc.date | date: "%d/%m/%Y" }}</small> —
      <a href="{{ doc.url | relative_url }}"><strong>{{ doc.title }}</strong></a>
      {% if doc.resumo %}<br><span>{{ doc.resumo }}</span>{% endif %}
    </li>
  {% endfor %}
</ul>

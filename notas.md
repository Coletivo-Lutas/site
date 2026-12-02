---
layout: page
title: "Notas Políticas"
permalink: /notas/
---

Posicionamentos públicos, manifestos e análises de conjuntura do **Coletivo Lutas**.

{% assign notas_ordenadas = site.notas | sort: "date" | reverse %}
<ul class="lista-publicacoes">
  {% for nota in notas_ordenadas %}
    <li>
      <small>{{ nota.date | date: "%d/%m/%Y" }}</small> —
      <a href="{{ nota.url | relative_url }}"><strong>{{ nota.title }}</strong></a>
      {% if nota.resumo %}<br><span>{{ nota.resumo }}</span>{% endif %}
    </li>
  {% endfor %}
</ul>

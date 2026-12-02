---
layout: page
title: ""
---

<div class="hero-coletivo">
  <img src="{{ '/assets/img/logo-completa.png' | relative_url }}" alt="Logo do Coletivo Lutas">
  <p>Espaço de organização, formação política e intervenção militante. Aqui você acompanha nossas notas públicas, análises de conjuntura, teses e resoluções aprovadas.</p>
  <p><a href="https://instagram.com/lutaspsol" target="_blank" rel="noopener noreferrer"><strong>Acompanhe o Coletivo Lutas no Instagram →</strong></a></p>
</div>


## Últimas Notas Políticas

{% assign notas_ordenadas = site.notas | sort: "date" | reverse %}
{% if notas_ordenadas.size > 0 %}
<ul class="lista-publicacoes">
  {% for nota in notas_ordenadas limit:5 %}
    <li>
      <small>{{ nota.date | date: "%d/%m/%Y" }}</small><br>
      <a href="{{ nota.url | relative_url }}"><strong>{{ nota.title }}</strong></a>
      {% if nota.resumo %}<br><span>{{ nota.resumo }}</span>{% endif %}
    </li>
  {% endfor %}
</ul>
<p><a href="{{ '/notas/' | relative_url }}"><strong>Ver todas as notas políticas →</strong></a></p>
{% else %}
<p><em>Nenhuma nota publicada até o momento.</em></p>
{% endif %}

## Resoluções e Documentos

{% assign docs_ordenados = site.documentos | sort: "date" | reverse %}
{% if docs_ordenados.size > 0 %}
<ul class="lista-publicacoes">
  {% for doc in docs_ordenados limit:5 %}
    <li>
      <small>{{ doc.date | date: "%d/%m/%Y" }}</small><br>
      <a href="{{ doc.url | relative_url }}"><strong>{{ doc.title }}</strong></a>
      {% if doc.resumo %}<br><span>{{ doc.resumo }}</span>{% endif %}
    </li>
  {% endfor %}
</ul>
<p><a href="{{ '/resolucoes/' | relative_url }}"><strong>Ver todas as resoluções e documentos →</strong></a></p>
{% else %}
<p><em>Nenhum documento publicado até o momento.</em></p>
{% endif %}

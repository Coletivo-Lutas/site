---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: page
title: "Coletivo Lutas"
list_title: "Publicações"
---

Espaço de organização, formação política e intervenção militante. Aqui você acompanha nossas notas públicas, análises de conjuntura, teses e resoluções aprovadas.

---

## Últimas Notas Políticas

{% assign notas_ordenadas = site.notas | sort: "date" | reverse %}
{% if notas_ordenadas.size > 0 %}
<ul>
  {% for nota in notas_ordenadas limit:5 %}
    <li>
      <small>{{ nota.date | date: "%d/%m/%Y" }}</small> —
      <a href="{{ nota.url | relative_url }}"><strong>{{ nota.title }}</strong></a>
      {% if nota.resumo %}<br><span>{{ nota.resumo }}</span>{% endif %}
    </li>
  {% endfor %}
</ul>
<p><a href="{{ '/notas/' | relative_url }}">Ver todas as notas políticas →</a></p>
{% else %}
<p><em>Nenhuma nota publicada até o momento.</em></p>
{% endif %}

---

## Resoluções e Documentos

{% assign docs_ordenados = site.documentos | sort: "date" | reverse %}
{% if docs_ordenados.size > 0 %}
<ul>
  {% for doc in docs_ordenados limit:5 %}
    <li>
      <small>{{ doc.date | date: "%d/%m/%Y" }}</small> —
      <a href="{{ doc.url | relative_url }}"><strong>{{ doc.title }}</strong></a>
    </li>
  {% endfor %}
</ul>
<p><a href="{{ '/resolucoes/' | relative_url }}">Ver todas as resoluções e documentos →</a></p>
{% else %}
<p><em>Nenhum documento publicado até o momento.</em></p>
{% endif %}

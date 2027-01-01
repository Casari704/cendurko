---
title: Výsledky
seo: Výsledky 2023 až 2025
popis: "Výsledky všech ročníků závodu zručnosti Cendurko: pořadí, časy a motorky jezdců."
siroka: true
---
<p class="roky">{% for r in site.data.vysledky %}<a class="stitek" href="#rok-{{ r.rok }}">{{ r.rok }}</a> {% endfor %}</p>

<p>Časy jsou včetně trestných sekund. DIS znamená diskvalifikaci kola, když jezdec úplně vynechal překážku nebo těžce porušil pravidla.</p>
{% for r in site.data.vysledky %}
<h2 id="rok-{{ r.rok }}">Výsledky {{ r.rok }}</h2>
<div class="tabulka" tabindex="0" role="region" aria-label="Výsledky {{ r.rok }}">
<table class="vysledky">
<thead><tr><th>Místo</th><th>Jméno</th><th>Nejlepší čas</th><th>Motocykl</th><th>1. kolo</th><th>2. kolo</th>{% if r.cisla %}<th>Číslo</th>{% endif %}</tr></thead>
<tbody>
{% for z in r.zavodnici %}<tr{% if z.misto != "" and z.misto <= 3 %} class="bedna"{% endif %}><td>{% if z.misto != "" %}{{ z.misto }}.{% else %}–{% endif %}</td><td><strong>{{ z.jmeno }}</strong>{% if z.cena != "" %}<br><span class="cena">{{ z.cena }}</span>{% endif %}</td><td><strong>{% if z.misto != "" %}{{ z.nej }}{% else %}odstoupil{% endif %}</strong></td><td>{{ z.moto }}</td><td>{{ z.k1 }}</td><td>{{ z.k2 }}</td>{% if r.cisla %}<td>{{ z.cislo }}</td>{% endif %}</tr>
{% endfor %}</tbody>
</table>
</div>
{% endfor %}

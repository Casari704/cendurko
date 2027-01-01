---
title: Registrace
seo: Registrace na závod
popis: "Registrace na Cendurko, závod zručnosti pro cestovní endura. Kdy se otevře, kdo může jet, startovné a trika."
---
{% assign f = site.data.udaje.registrace_odkaz %}{% if site.data.udaje.registrace_otevrena == "ano" or page.zkouska %}
**Registrace je otevřená.** Vyplň přihlášku přímo tady na webu.

{% if f contains "docs.google.com/forms" %}<iframe class="prihlaska" src="{{ f | split: "?" | first }}?embedded=true" title="Přihláška na Cendurko">Načítám přihlášku…</iframe>

Nezobrazuje se ti formulář? [Otevři ho v nové kartě]({{ f }}).
{% else %}<p><a class="stitek tlac" href="{{ f }}">Přihlásit se</a></p>
{% endif %}
{% else %}
**Registrace zatím není otevřená.** Jakmile ji spustíme, určitě se to dozvíš na našem [Facebooku]({{ site.data.udaje.facebook }}) a [YouTube]({{ site.data.udaje.youtube }}). Bývá to asi 3 měsíce před akcí.

**Registrovat se budeš přímo tady.** Na této stránce se objeví přihláška, kterou vyplníš a odešleš rovnou na webu.
{% endif %}

- Závod je pro 40 závodníků. Dopsat se na místě jde, jen když zbude místo.
- Soutěží se na dvouválcových cestovních endurech od 450 ccm. Výjimku lze domluvit, zejména ženám obvykle povolujeme jednoválce.
- Závodit se může od 18 let.
- Startovné se platí s přihláškou. Jeho výši zveřejníme před otevřením registrace.
- Triko si objednáš a zaplatíš rovnou s přihláškou, dostaneš ho před startem. Vyrábíme je na zakázku, na místě jich bude jen pár kusů.
- Než se přihlásíš, přečti si [pravidla](pravidla.html).

Máš dotaz? Napiš na [{{ site.data.udaje.email }}](mailto:{{ site.data.udaje.email }}).

{% include seznam.html %}

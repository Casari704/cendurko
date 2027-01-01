---
title: Registrace
seo: Registrace na závod
popis: "Registrace na Cendurko, závod zručnosti pro cestovní endura. Kdy se otevře, kdo může jet, startovné a trika."
---
{% assign f = site.data.udaje.registrace_odkaz %}**Registrovat se budeš přímo tady na webu.** Otevíráme asi 3 měsíce před akcí. Spuštění určitě zachytíš na našem [Facebooku]({{ site.data.udaje.facebook }}) a [YouTube]({{ site.data.udaje.youtube }}). Jakmile přihlášky běží, vyplníš formulář tady dole a odešleš.

<iframe class="prihlaska" src="{{ f | split: "?" | first }}?embedded=true" title="Přihláška na Cendurko">Načítám přihlášku…</iframe>

<p><button type="button" class="stitek tlac" id="zvetsit">Zvětšit formulář</button></p>

Nezobrazuje se ti formulář? [Otevři ho v nové kartě]({{ f }}).

<script>
(function(){
var o=document.querySelector('.prihlaska'),t=document.getElementById('zvetsit'),n=0;
function velke(v){o.classList.toggle('velka',v);t.textContent=v?'Zmenšit formulář':'Zvětšit formulář'}
t.onclick=function(){velke(!o.classList.contains('velka'))};
// Klepnutí do formuláře ho roztáhne na celou délku.
addEventListener('blur',function(){setTimeout(function(){if(document.activeElement===o)velke(true)},0)});
// Po odeslání se načte krátké potvrzení, okno se zase zmenší.
o.addEventListener('load',function(){if(n++){velke(false);o.scrollIntoView({block:'center'})}});
})();
</script>

- Závod je pro 40 závodníků. Dopsat se na místě jde, jen když zbude místo.
- Soutěží se na dvouválcových cestovních endurech od 450 ccm. Výjimku lze domluvit, zejména ženám obvykle povolujeme jednoválce.
- Závodit se může od 18 let.
- Startovné se platí s přihláškou. Jeho výši zveřejníme před otevřením registrace.
- Triko si objednáš a zaplatíš rovnou s přihláškou, dostaneš ho před startem. Vyrábíme je na zakázku, na místě jich bude jen pár kusů.
- Než se přihlásíš, přečti si [pravidla](pravidla.html).

Máš dotaz? Napiš na [{{ site.data.udaje.email }}](mailto:{{ site.data.udaje.email }}).

{% include seznam.html %}

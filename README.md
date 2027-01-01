# Web Cendurko

Web běží na GitHub Pages. Po uložení změny se sám přegeneruje, obvykle do pár minut.

## Jak něco změnit

1. Otevři soubor podle tabulky a klikni na tužku vpravo nahoře.
2. Přepiš text.
3. Klikni na **Commit changes**.

| Co chceš změnit | Soubor |
|---|---|
| Ročník, termín, zprávu na úvodu, program, odkaz na registraci, e-mail | `_data/udaje.yml` |
| Barvu dresu maskota (černo-oranžový nebo zelený) | `_data/udaje.yml`, řádek `dres` |
| Partnery | `_data/partneri.yml` |
| Fotky a videa | `_data/galerie.yml` |
| Pravidla a ceny | `pravidla.md` |
| Registraci, OFF trasu, mapu, výsledky | `registrace.md`, `off.md`, `mapa.md`, `vysledky.md` |
| Vzhled | `css/style.css` |

Repozitář je veřejný. Nedávej sem hesla, telefony ani seznamy přihlášených.

## Otevření registrace

V `_data/udaje.yml` změň `registrace_otevrena: "ne"` na `"ano"` a v Google formuláři zapni přijímání odpovědí. Zavírá se stejně. Náhled i při zavřené registraci je na stránce `registrace-zkouska.html`, kterou vyhledávače neukazují.

Seznam zaplacených závodníků se načítá z Google tabulky „02-Registrace pro WEB“ (jen číslo, jméno, motocykl). Zapíná se přes `seznam_zobrazit: "ano"`. Před otevřením smaž zkušební přihlášky. Tabulku s přihláškami nikdy nezveřejňuj, jsou v ní kontakty.

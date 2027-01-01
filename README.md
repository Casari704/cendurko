# Web Cendurko

Web běží na GitHub Pages. Po uložení změny se sám přegeneruje, obvykle do pár minut.

## Jak něco změnit

1. Otevři soubor podle tabulky a klikni na tužku vpravo nahoře.
2. Přepiš text.
3. Klikni na **Commit changes**.

| Co chceš změnit | Soubor |
|---|---|
| Ročník, termín, zprávu na úvodu, program, počet míst, e-mail, odkazy na sítě a formulář | `_data/udaje.yml` |
| Barvu dresu maskota (černo-oranžový nebo zelený) | `_data/udaje.yml`, řádek `dres` |
| Texty na úvodní stránce („Co tě čeká“) | `index.html` |
| Pravidla, kategorie a ceny | `pravidla.md` |
| Texty na stránkách Registrace, OFF trasa, Na místě | `registrace.md`, `off.md`, `mapa.md` |
| Fotky a videa | `_data/galerie.yml`, obrázky do složky `img` |
| Výsledky | `_data/vysledky.yml` |
| Partnery | `_data/partneri.yml`, loga do složky `img` |
| Barvy a vzhled | `css/style.css` |

Pozor na uvozovky: v souborech `.yml` musí text zůstat mezi `"` a `"`, uvnitř používej české „takhle“. Odsazení mezerami neměň. Když uděláš chybu, web zůstane v poslední funkční verzi a v záložce Actions uvidíš červený křížek. Starší verzi najdeš u souboru pod tlačítkem History.

Repozitář je veřejný. Nedávej sem hesla, telefony ani seznamy přihlášených.

## Otevření registrace

V Google formuláři zapni přijímání odpovědí. Zavírá se stejně. Na webu se nic nemění, formulář je na stránce Registrace pořád a sám ukáže, že je zavřený.

Seznam zaplacených závodníků se načítá z Google tabulky „02-Registrace pro WEB“ (jen číslo, jméno, motocykl). Plní ji skript v tabulce „01-Cendurko 29 - Registrace“ (Rozšíření, Apps Script), ručně ji neupravuj. Před otevřením smaž zkušební přihlášky. Tabulku s přihláškami nikdy nezveřejňuj, jsou v ní kontakty.

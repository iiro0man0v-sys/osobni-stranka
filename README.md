# Osobní stránka – Ivan Romanov

Jednoduchá osobní webová stránka studenta 3. ročníku IT na SPŠE Ječná. Obsahuje sekce O mně, ukázky vybraných projektů (hra v Unity, Telegram bot v Pythonu, IoT projekt s FastAPI), tabulku dovedností a kontakt. Stránka je udělaná mobile-first, ovládá se i klávesnicí a splňuje požadavky přístupnosti WCAG 2.2 na úrovni AA (viz [ACCESSIBILITY.md](ACCESSIBILITY.md)).

## Nasazená verze

Stránka je nasazená přes GitHub Pages na adrese: <https://iiro0man0v-sys.github.io/osobni-stranka/>

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `@media (min-width: 40em)` | Navigace se dá do řádku a sekce O mně vedle sebe, aby se lépe využilo místo na tabletu. |
| `@media (min-width: 60em)` | Projekty se přepnou do dvou sloupců a stránka se trochu rozšíří pro pohodlnější čtení na notebooku. |
| `@media (min-width: 80em)` | Projekty jsou ve třech sloupcích vedle sebe, aby se dobře využil prostor na širokém monitoru. |
| `@media (prefers-color-scheme: dark)` | Přepnou se barvy v `:root` (i posuvníky přes `color-scheme`) na tmavé s dobrým kontrastem, aby stránka v tmavém režimu neoslňovala. |
| `@media (prefers-contrast: more)` | Zvýší se kontrast na úroveň AAA, zesílí se rámečky a podtrhnou se všechny odkazy, aby byl text lépe čitelný. |
| `@media (prefers-reduced-motion: reduce)` | Vypnou se všechny animace, přechody a plynulé rolování, aby pohyb nerušil uživatele citlivé na animace. |
| `@media (prefers-reduced-transparency: reduce)` | Průhledné pozadí karet a rozostření (`backdrop-filter`) se nahradí plnou barvou kvůli lepší čitelnosti textu. |
| `@media (forced-colors: active)` | Rámečky karet, tlačítek i fokus se vykreslí systémovými barvami přes `border` a `outline`, aby byly prvky vidět i ve vysokém kontrastu Windows. |

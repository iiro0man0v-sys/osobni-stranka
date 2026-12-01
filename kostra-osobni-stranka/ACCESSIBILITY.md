# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 94 / 100 (chybějící atributy a popisy) | 100 / 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 1 Contrast Error (fokus skip linku), upozornění na alt texty | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Skip link měl špatně viditelný fokus na světlém pozadí | Všechny prvky ovladatelné přes Tab a Enter, fokus je všude dobře viditelný |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Anglické nadpisy projektů a citát neměly nastavený atribut `lang="en"` | Ruční kontrola HTML | `15e4bbd` | 3.1.2 |
| Obrázky měly příliš obecné nebo nicneříkající `alt` popisky (např. „Moje krásná fotka“, „Foto bota“) | WAVE a ruční kontrola | `072b85b` | 1.1.1 |
| Fokus u `.skip-link` používal žlutou barvu na světlém pozadí s nízkým kontrastem (1,58:1) | WAVE a test klávesnicí | `3554e62` | 1.4.11, 2.4.7 |
| Odkazy neměly zaručenou minimální klikací plochu a chyběl `scroll-padding-top` | Kontrola podle WCAG 2.2 v DevTools | `c771d28` | 2.5.8, 2.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepnula do tmavého režimu, text i odkazy zůstaly dobře čitelné a posuvník ztmavl | Ano |
| prefers-contrast: more | Text má maximální kontrast, okraje zesílily, zmizela průhlednost a všechny odkazy jsou podtržené | Ano |
| prefers-reduced-motion: reduce | Vypnula se animace karet, přechody při najetí i plynulé rolování | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné karty a `backdrop-filter` se nahradily plnou barvou | Ano |
| forced-colors: active | Stránka převzala systémové barvy, okraje karet, tlačítek a fokus zůstaly viditelné | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky v `index.html` mají popisný atribut `alt` (`072b85b`). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předem nahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video se zvukovou stopou. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`), správná hierarchie nadpisů `h1`–`h3` a tabulka s `caption`, `thead`, `tbody` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému čtení shora dolů, CSS grid/flex ho nijak nepřehazuje. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn ani popis na stránce neodkazuje jen na tvar, polohu nebo barvu. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje na výšku i na šířku bez uzamčení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné formuláře ani vstupní pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy v textu jsou podtržené (`text-decoration: underline`), navigace má ohraničení a tabulka jasnou strukturu, takže informace nestojí jen na barvě. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Texty, odkazy i nadpisy splňují minimálně 4,5:1 ve světlém i tmavém režimu (v `prefers-contrast: more` dosahují AAA). |
| 1.4.4 | Resize Text | AA | Splněno | Písmo i rozestupy jsou v relativních jednotkách (`rem`, `em`, `%`), při zvětšení textu na 200 % nic nezmizí ani se nepřekrývá. |
| 1.4.5 | Images of Text | AA | Splněno | Nadpisy i odkazy jsou normální HTML text, nikde není použit text v obrázku místo textu. |
| 1.4.10 | Reflow | AA | Splněno | Na šířce 320 px (i při 400% zoomu) se obsah plynule skládá pod sebe bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet, tabulky, navigačních tlačítek i obrys `:focus-visible` mají kontrast přes 3:1 oproti okolí (`3554e62`). |
| 1.4.12 | Text Spacing | AA | Splněno | Po přepsání `line-height`, `letter-spacing` a `word-spacing` v DevTools se žádný text neořezává ani nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Na stránce se při najetí myší ani při fokusu nezobrazuje žádný dodatečný vyskakovací obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky (skip link, navigace, e-mailový odkaz) jdou ovládat klávesnicí (`Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus se nikde nezasekne, z každého prvku jde normálně odtabovat dál. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednopísmenné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediný pohyb je krátká vstupní animace karet (0,4 s) při načtení, která neběží opakovaně a lze ji vypnout přes `prefers-reduced-motion`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce nic nebliká. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je viditelný odkaz `.skip-link` („Přejít na obsah“) vedoucí na `<main id="obsah" tabindex="-1">`. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný `<title>Ivan Romanov – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu při tabování přesně kopíruje pořadí v DOM: skip link → navigace → e-mail v kontaktech. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Každý odkaz má srozumitelný text sám o sobě („Přejít na obsah“, názvy sekcí v navigaci, e-mailová adresa). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednoduchou jednostránkovou prezentaci, ne o web s více podstránkami. |
| 2.4.6 | Headings and Labels | AA | Splněno | Sekce mají jasné a popisné nadpisy („O mně“, „Projekty“, „Dovednosti“, „Kontakt“). |
| 2.4.7 | Focus Visible | AA | Splněno | Všechny interaktivní prvky mají výrazný `outline` přes `:focus-visible` ve všech režimech (`3554e62`). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce nejsou žádné `fixed` ani `sticky` prvky, které by mohly zakrýt fokus, a v CSS je nastaven `scroll-padding-top` i `scroll-margin-top` (`c771d28`). |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková ani tahová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardně až při uvolnění tlačítka myši (`click`). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu bez jiného přepsaného `aria-label`. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nereaguje na pohyb zařízení ani zatřesení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádné ovládání tažením (drag and drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | `.skip-link` a `nav a` mají `min-height: 2.75rem; min-width: 2.75rem` a odkaz v `address` má `min-height: 1.5rem` s paddingem (`c771d28`). |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk je nastaven v `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Anglický citát v hlavičce a anglické názvy projektů mají atribut `lang="en"` (`15e4bbd`). |
| 3.2.1 | On Focus | A | Splněno | Přesun fokusu na žádný prvek nevyvolá změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky ani přepínače měnící nastavení. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka s jednou navigací (pořadí se nikde nemění). |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné typy prvků (karty projektů, odkazy navigace) mají stejný vzhled i funkci. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Jde o jednostránkovou prezentaci bez opakovaného bloku nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole pro uživatele. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář s validací vstupu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nezpracovává právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není formulář ani vícekrokové zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není žádné přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity nativní sémantické HTML prvky (`a`, `nav`, `table`, `main`) se správnými názvy, rolemi a atributy (`aria-labelledby`, `aria-label`). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy. |

# Zpráva o přístupnosti

Stránka: osobní stránka Kryštofa Dopity (`index.html`, `css/style.css`).
Cíl: WCAG 2.2, úroveň AA.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | Nespuštěno (WAVE jsem pustil až po opravách) | 0 Errors, 0 Contrast Errors; 2 Alerts „Possible heading“ u odkazů v kontaktu, nejde o nadpisy, ale o samostatné odkazy, proto je nechávám |
| Validátor W3C (validator.w3.org) | 0 chyb, 0 varování | 0 chyb, 0 varování |
| Test klávesnicí | Všechny odkazy jdou projít Tab i Shift+Tab, fokus je vidět, nikde neuvíznu, skip link funguje | Beze změny, vše v pořádku |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkazy na e-mail a GitHub v kontaktu byly vysoké jen 17 px, minimum je 24 px | Ruční měření velikosti odkazů v DevTools | `84cc20a` | 2.5.8 |
| Alternativní texty obrázků byly delší než 100 znaků (mapa LETHE asi 150), čtečka je četla zbytečně dlouho; trasu hrou jsem přesunul do odstavce | Ruční kontrola, WAVE hlásí dlouhý alt jako Alert | `8fb3323` | 1.1.1 |
| Anglický název hry Escape from the Island neměl `lang="en"`, čtečka ho četla česky | Ruční kontrola textů na stránce | `2e62d85` | 3.1.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, tmavé posuvníky; kontrast textu 15,3 : 1, odkazů 8,9 : 1 | Ano |
| prefers-contrast: more | Černý text na bílé (21 : 1), odkazy 10,6 : 1 a podtržené, okraje 2 px, bez přechodu na pozadí | Ano |
| prefers-reduced-motion: reduce | Karty se neanimují, odkazy nemají přechod, rolování není plynulé | Ano |
| prefers-reduced-transparency: reduce | Karty mají plnou barvu a bez rozmazání pozadí | Ano |
| forced-colors: active | Karty, tabulka a skip link mají okraj v systémové barvě, fokus je vidět | Ano |
| dark + contrast: more (kombinace) | Bílý text na černém (21 : 1), odkazy 13,5 : 1, bílé okraje | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/. Kritérium 4.1.1 Parsing bylo ve verzi 2.2
odstraněno, proto v tabulce není. Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny tři obrázky projektů mají výstižný `alt` |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | `header`, `nav`, `main`, `section`, `article`, `footer`, nadpisy h1 až h3, tabulka s `caption` a `th scope` |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá pořadí na obrazovce, grid ho nemění |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn se neodkazuje jen na tvar, polohu nebo barvu |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku, orientace není zamčená |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není formulář |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, barva není jediné rozlišení |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text 15,9 : 1, odkazy přes 5,7 : 1 ve světlém, přes 7,9 : 1 v tmavém režimu |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti v `rem`, při přiblížení na 200 % se nic neztratí |
| 1.4.5 | Images of Text | AA | Splněno | Text je skutečný text; popisky v mapě LETHE jsou součást ilustrace a cesta hrou je i v odstavci |
| 1.4.10 | Reflow | AA | Splněno | Na šířce 320 px (400 %) bez vodorovného posouvání |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet a tabulky 4,8 : 1, fokus je obrys 3 px v barvě odkazu |
| 1.4.12 | Text Spacing | AA | Splněno | Po přepsání `line-height`, `letter-spacing` a `word-spacing` se nic neořízne ani nepřekrývá |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani fokusu se neobjevuje žádný další obsah |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jdou ovládat klávesnicí |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tab i Shift+Tab projdou celou stránku, nikde neuvíznu |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná animace karet trvá 0,6 s, nic se nehýbe déle než 5 s |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ skočí na `main` |
| 2.4.2 | Page Titled | A | Splněno | Titulek „Kryštof Dopita – osobní stránka“ |
| 2.4.3 | Focus Order | A | Splněno | Fokus jde v pořadí skip link, menu, odkazy projektů, kontakt |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Text odkazů říká, kam vedou, např. „Zdrojový kód hry LETHE na GitHubu“ |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Stránka je jediná, není součástí sady stránek |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy popisují obsah sekcí |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` dává odkazům obrys 3 px |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na stránce není pevně ukotvený prvek, fokus nic nezakrývá |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nepoužívá gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až po puštění tlačítka (výchozí chování prohlížeče) |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název odkazů je stejný jako viditelný text |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce se nic netáhne |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v menu 42 px, v kontaktu 34 px; odkazy ve větách spadají pod výjimku |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | Anglický název hry má `lang="en"` |
| 3.2.1 | On Focus | A | Splněno | Fokus nezpůsobí žádnou změnu kontextu |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou formulářové prvky |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Stránka je jediná, navigace se neopakuje na dalších stránkách |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Stránka je jediná |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka je jediná a nemá mechanismus nápovědy |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce není formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Na stránce není formulář |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Uživatel nic nezadává |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Jen nativní odkazy s textem, žádné vlastní ovládací prvky |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nic samo nemění, nejsou stavové zprávy |

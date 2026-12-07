# Osobní stránka

Osobní webová stránka Kryštofa Dopity. Obsahuje krátké představení, tři projekty s obrázky, tabulku dovedností a kontakt.
Stránka se přizpůsobuje šířce okna i nastavení systému (tmavý režim, vyšší kontrast, omezení pohybu a průhlednosti, vynucené barvy) a splňuje WCAG 2.2 na úrovni AA.

Nasazená stránka: https://krystofdopita.github.io/osobni-stranka/

Stránka se nasazuje automaticky přes GitHub Actions po každém pushi do větve `main`.
Zpráva o přístupnosti je v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width: 40em`, `60em`, `80em` | Na mobilu je menu pod sebou a projekty v jednom sloupci, na širším displeji se menu dá vedle sebe a projekty do dvou a tří sloupců, aby nevznikal vodorovný posuvník a místo se dobře využilo. |
| `prefers-color-scheme: dark` | Když má uživatel v systému tmavý režim, změní se barvy v proměnných na tmavé pozadí a světlý text a přizpůsobí se i posuvníky, aby stránka v noci neoslňovala. |
| `prefers-reduced-motion: reduce` | Vypne animaci karet, přechod barvy odkazů a plynulé rolování, protože pohyb může lidem s poruchou rovnováhy dělat zle. Žádná informace se nepředává jen pohybem. |
| `prefers-reduced-transparency: reduce` | Poloprůhledné pozadí karet s rozmazáním se nahradí plnou barvou, protože průhlednost zhoršuje čitelnost textu. |
| `prefers-contrast: more` | Text je černý na bílé s kontrastem AAA, okraje jsou silnější, odkazy podtržené a zmizí přechod na pozadí, aby text dobře přečetli i slabozrací. |
| `prefers-color-scheme: dark` and `prefers-contrast: more` | Kombinace obou nastavení: bílý text na černém pozadí s kontrastem AAA, aby vyšší kontrast nepřepnul tmavou stránku na bílou. |
| `forced-colors: active` | Při vysokém kontrastu ve Windows mají karty, tabulka, skip link a fokus okraje v systémových barvách, protože stíny a vlastní barvy v tomto režimu zmizí. |

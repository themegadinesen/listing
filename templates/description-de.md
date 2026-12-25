# German text template

Replace everything in `{ }`. Use only facts from `info.md`, the photos or the user.

## Title

`{MARKE} Socken {ANZAHL} Paar {Geschenkbox} {FARBE} {Unisex|Herren} {GRÖSSE} neu`

- Leave out "Geschenkbox" if there is no box, and "neu" if it isn't new. "Gr." before the size is optional.
- Write "Herren" only if the label or the user says so.
- Title limits: eBay's form allowed 80 characters. For the other sites, check the counter in the form.

## Description

```
Verkaufe {ANZAHL} Paar {MARKE} {Unisex-Socken|Herrensocken} in {FARBE}, Größe {GRÖSSE}{, in der Geschenkbox}.

Ich habe noch mehr davon, bei Bedarf einfach kurz schreiben!

Privatverkauf: Der Verkauf erfolgt unter Ausschluss jeglicher Sachmängelhaftung. Keine Garantie, keine Rücknahme.
```

- Keep the "noch mehr" line only if `info.md` says there is more in stock.
- For several packs, you can add the split after the size, for example "(3 Packungen mit je 2 Paar)".
- "Privatverkauf" is only for genuinely private sales.

## Example

Title: `Tommy Hilfiger Socken 5 Paar Geschenkbox schwarz Unisex 39-42 neu`

```
Verkaufe 5 Paar Tommy Hilfiger Unisex-Socken in Schwarz, Größe 39-42, in der Geschenkbox.

Ich habe noch mehr davon, bei Bedarf einfach kurz schreiben!

Privatverkauf: Der Verkauf erfolgt unter Ausschluss jeglicher Sachmängelhaftung. Keine Garantie, keine Rücknahme.
```

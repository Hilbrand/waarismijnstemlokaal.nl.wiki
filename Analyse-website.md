# Ideeën voor analytische informatie

Een eerste versie van implementatie is te vinden op https://hilbrand.github.io/slt
Broncode: https://github.com/hilbrand/slt

- Grafiek tabel met per toegankelijkheid: ja,nee,onbekend in balk
- Ook als tabel beschikbaar
- Toegankelijkheid per gemeente in percentages (kaart?)
  - Checkbox voor specifieke toegankelijkheid
- Historische data, dus verloop van toegankelijkheid
  - Lijnen grafiek met ja/nee/onbekend. X-as = verkiezingen, y-as is percentage
  - Lijst selectie gemeente, heel Nederland

## Json nodig:

- Per gemeente per toegankelijkheid historische data
- Landelijk per toegankelijkheid historische data
- Per gemeente som van stemlokaties toegankelijkheden
- Landelijk alle toegankelijkheden laatste verkiezing

## Uitdagingen

Overzeese gemeenten, geen RDNew.

## Techniek

framework: svelte(kit) https://github.com/sveltejs/svelte
Een eerste implementatie heb ik met Vue gemaakt zodat de site zonder webserver kan draaien en volledig statische html (+ javascript) is.
Met svelte is er altijd een webserver nodig (Wel mogelijk om statisch te genereren, in theorie. Maar door dynamische aspect, dat is, elke gemeente eigen pagina, is dit niet mogelijk (ten minste, het lijkt niet mogelijk)

## Paginas

### Toon toegankelijk op kaart per gemeente

- Selectie box waar 1 toegankelijkheid kan worden aangevinkt
- Toon kaart met gemeenten (=> hergebruik gemeente.json uit verkiezingenuitslagen)
- Als toegankelijkheid aangevinkt toon op kaart aantal? of iets met kleur?

### Tabel per gemeente van toegankelijkheden

- Toon tabel met balken:
  - Totaal aantal stembureaus
  - Per toegankelijkheid tabel met aantal stemlokaties en toegankelijkheids gegevens 

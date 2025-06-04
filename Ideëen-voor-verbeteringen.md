# Ideëen voor verbeteringen

Dit is een lijstje met ideëen of dingen die opgevallen zijn en waar iets mee gedaan zou kunnen worden.
Het kan zijn dat wat hier opgeschreven is niet nuttig is, of niet klopt met hoe de website werkt.

## Inhoudelijk

- Contactgegevens gemeente en Verkiezingswebsite gemeente lijken me generiek.
- stembureau nummer: iets zeggen over EML nummer
- tijden velden: date time velden html 
- locatie via PDOK locatie service? (gebeurt al?)

 
## Algemeen

- Nederlands en Engels wordt door elkaar gebruikt in naming van variabelen.
- Uitzonderingen specifieke verkiezingen in code in kaart brengen.
- Generiek maken verkiezingsdatum (en verwijdingen naar vorige verkiezingen?)
- Google tag manager eruit?

## Kaart

- googlemap/openlayers opties verwijderen?

### Op gemeente nivo

- Zoeken limiteren tot gemeente
- Toon kader rondom gemeentegrens
- geografie beperken tot gemeente grens.

## Embedded

- minder erboven. 

## Bestanden structuur

- Docker container start directory nu zelfde als root repository, daardoor loopt eea door elkaar.
- templates -> gemeente login in eigen subdirectory? bv `gemeente/`
- gemeente pagina's eigen base.html
- include bestanden eigen directory
- naamgeving bestanden: alles Nederlands?


## Productie/Docker

- Apps niet opstarten als root in docker containers
- Scripts e.d. niet meer inladen via een cdn, alles zelf hosten.

## Grote wijzigngen

- CBS data eruit en dynamisch ophalen via PDOK locatie server: https://api.pdok.nl/bzk/locatieserver/search/v3_1/ui/#/Locatieserver/free

## CSS

- Vervang $color e.d. uit _variables.scss voor echte css variable var(--color)
- split css nodig voor main site van css nodig voor invoer gegevens.

## Variabelen

- naam verkiezing
- datum verkiezing
- naam vorige verkiezingen
- uiterste aanlever datum stembureaus

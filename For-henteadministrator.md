# For henteadministrator

Den som administrerer henting må ha loppetelefonen og en PC (eller Mac) med Internett-tilgang. PCen må ha en nokså moderne nettleser (siste versjon av Firefox, Chrome, Safari e.l. - Internet Explorer 11 støttes dessverre ikke pr nå.). 

Alle som skal hente må gi sine telefonnummer til hente-administrator.

Slik brukes loppisadmin-grensesnittet:
1. For å få tilgang må administrator få tilsendt en hemmelig lenke fra Hallvord
1. Første steg er å legge inn navn og nummer på kveldens hentere. Det gjøres med å klikke tannhjulet oppe til høyre og så “Hentere”: 
![Hentere-meny](https://github.com/hallvors/loppisadmin/blob/master/docs/images/conf-hentere.png?raw=true)<br>_Merk:_ data her lagres bare på administrators egen PC. Dersom en annen administrator også hjelper til eller tar over og bruker en annen datamaskin, må denne også legge inn nummer. Det er gjort slik fordi liste over de som skal hente antagelig vil variere en god del fra kveld til kveld.
1. I øverste rad i tabellen kan jobber filtreres bort. For eksempel: for å vise bare jobber som MÅ hentes tirsdag, klikk “On” og “To” for å de-aktivere dem, kryss så av for “Bare valgte dager”:
![Skjermbilde av filtering på hentedag](https://github.com/hallvors/loppisadmin/blob/master/docs/images/filter-days.png?raw=true)
1. Visning av jobber som skal hentes med stor/liten bil kan skrus av og på ved å klikke biltype-bildene øverst - svart kant betyr aktiv:<br>
![Type bil](https://github.com/hallvors/loppisadmin/blob/master/docs/images/filter-cartype.png?raw=true)
1. Det er også andre filtermuligheter - både fritekstsøk og typer lopper.
For hver jobb vises i utgangspunktet adresse, type bil, type lopper, estimert kvalitet, hentedager, status, og avmerkingsmulighet for å velge denne jobben.<br>
![Skjermdump syner informasjon som vises](https://github.com/hallvors/loppisadmin/blob/master/docs/images/job-default-info.png?raw=true)
1. Ved å klikke på adresse vil det komme opp flere detaljer, inkludert mulighet til å redigere informasjonen for å endre telefon, adresse, informasjon om loppene, hentetidspunkt og biltype. Her kan det også legges inn kommentarer fra administrator eller hentere.
1. Det er mulig å merke en eller flere jobber for å kontakte givere eller sende dem til hentere. Når relevante jobber er valgt med avkrysningsboksen til høyre, kan administrator høyre-klikke for å få opp muligheter for å kontakte giver(e), sende jobb(er) til hentere, oppdatere status for alle valgte, eller åpne Google Maps og vise hvor valgte jobber er:<br>
![Skjermdump syner menu](https://github.com/hallvors/loppisadmin/blob/master/docs/images/menu.png?raw=true)
1. “SMS til giver”-funksjonen har standard-svar som kan velges og eventuelt tilpasses før utsending:<br>
![Skjermdump syner meny for raske svar](https://github.com/hallvors/loppisadmin/blob/master/docs/images/quickreplies.png?raw=true)

1. Når jobb(er) sendes til henter, vises alle hentere som er lagt inn for kvelden. Ønsket person må merkes før det er mulig å sende:<br>
![Skjermdump syner hvordan velge henter](https://github.com/hallvors/loppisadmin/blob/master/docs/images/send-to-fetcher.png?raw=true)
1. Hentere får lenke til en side med detaljer om hentejobben, samt knapper for å merke jobben som akseptert (status settes til “hentes”) og ferdig hentet. Administrator kan ikke oppdatere status for jobber som er akseptert av en henter:<br>
![Skjermdump syner status under henting](https://github.com/hallvors/loppisadmin/blob/master/docs/images/fetching-now-state.png?raw=true)

## Viktige ting å være klar over:

* Givere kan svare på meldinger som blir sendt via systemet. Svarene kommer til loppetelefonen. Meldingene som sendes til givere, vises derimot ikke på loppetelefonen. Det kan være lurt å unngå å sende mange forskjellige spørsmål gjennom systemet, for da blir det vanskelig å beholde oversikten over hva som blir svart på.

* Det lønner seg for hente-administrator å gå gjennom dagens jobber litt på forhånd. Det er bra om en del givere kan kontaktes for å få bekreftet at de er hjemme før henting begynner klokka 17. Det er lite effektiv bruk av biler og hentere om de må sitte og ringe folk som ikke er hjemme enda. Bruk gjerne statusen Klar til henting på jobber som er bekreftet klare.

* Status som “Hentes”, “Hentet” oppdateres ikke automatisk av tekniske og praktiske årsaker. Administrator bør med jevne mellomrom klikke “Oppdater data” i tannhjul-menyen oppe til høyre for å ha oversikt over hvilke jobber som er akseptert av hentere:


![Skjermdump syner informasjon som vises](https://github.com/hallvors/loppisadmin/blob/master/docs/images/conf-update-data.png?raw=true)

(Her har systemet noe forbedringspotensiale..)
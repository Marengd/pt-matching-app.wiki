# Database

### Het geordend en overzichtelijk opslaan van data in vaste structuur en kolommen.

<br>

## Inleiding <br>
Het is de bedoeling dat we een database koppelen aan onze Matching applicatie om data in te verzamelen en uit op te halen. Tijdens de Backend werkgroepen zijn we geïntroduceerd aan MongoDB om dit te realiseren.

<br>

## Onderzoek <br>
Aan ons de taak om een MongoDB Atlas Database op te zetten en deze te verbinden met onze Webapplicatie. Zodat we hier data in kunnen verzamelen en deze data op een bepaalde manier weer kunnen geven in onze webapplicatie. 

<br>

## Resultaat <br>
Voor het opzetten van de database via MongoDB heb ik eerst de officiële uitleg op de website van MongoDB gevolgd. De eerste keer dat ik hiermee aan de slag ging kwam ik niet verder dan het aanmaken van een account. De tweede poging leek een geslaagde poging totdat ik mijn database probeerde te verbinden met mijn webapplicatie. Na online gezocht te hebben naar een oplossing voor dit probleem slaagde ik er die dag helaas niet in om mijn database te verbinden met mijn webapplicatie.

De eerstvolgende Backend bijeenkomst kwam ik erachter dat ik een onmisbaar detail vergeten was. In de uitleg heb ik gelezen dat ik een 'Cluster' aan moest maken, maar heb ik nergens voorbij zien komen dat ik binnen de collectie van een cluster de database aanmaak. Na deze aangemaakt te hebben slaagde ik erin om mijn database te verbinden met mijn webapplicatie. Voor mijn webapplicatie gebruik ik MongoDB om gebruikersgegevens zoals een gebruikersnaam, email en een versleuteld wachtwoord op te slaan. Doordat deze data opgeslagen is in de database is het mogelijk om met deze gegevens in te loggen op mijn webapplicatie. Daarnaast haal ik de gebruikersnaam en het bijbehorende e-mailadres op om deze weer te geven in mijn webapplicatie. 

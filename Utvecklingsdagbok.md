# 17/03-19

## Vad har du gjort?
Jag har gjort så att man kan göra inlägg som syns på startsidan och som man kan se vem som har gjort det.

## Vilka problem stötte du på?
Det var inte så svårt att göra själva funktionen som lade in texten som man hade skrivit i inlägget, eftersom det i princip var samma kod som när man gjorde sin profilsida. Det var dock lite knepigt att göra så att man kunde se vem som hade gjort inlägget, eftersom jag behövde göra en inner-join, men det löste sig till slut. Det var också ganska svårt att lista ut hur jag skulle få alla inlägg att läggas upp på rad i en lista och inte huller om buller, men med lite css knep så gick det.

## Vad ska du göra nästa gång?
Det här var sista tillfället att arbeta med det här projektet.


# 16/03-19

## Vad har du gjort?
Jag har gjort så att man kan skapa och redigera information om sig själv på profilsidan. Jag gjorde även så att man kan se sitt användarnamn uppe i vänstra hörnet på startsidan. Jag löste även ett till problem med mitt inloggningssystem där bara den som var senast registrerad, alltså den som låg längst ner i listan på databasen, kunde visa sin profillista p.g.a ett fel med en loop.

## Vilka problem stötte du på?
Jag stötte på en hel del problem när jag försökte göra så att man kunde redigera informationen på profilsidan. Bland annat så var det väldigt svårt att få koden rätt så att databasen uppdaterade texten om det redan fanns text på den användarens profil och inte lade till en ny rad i listan istället. Sedan så var det svårt att lista ut hur jag skulle få texten som fanns på databasen att komma upp på sidan. Det var också jättekrångligt att komma på ett bra sätt att göra så att sidan inte krashade om du var inloggad men aldrig hade skrivit något på din profil förut, eftersom koden som visade texten från databasen inte hade någon lösning om det inte fanns någon text att hämta.

## Vad ska du göra nästa gång?
Nästa gång så ska jag börja på att implementera inläggs-funktionen.


# 14/03-19

## Vad har du gjort?
Jag förbättrade mitt inloggningssystem, implementerade Bcrypt och gjorde så att man bara kan komma in på profilsidan om man är inloggad. Började även på att försöka implementera profil-redigering

## Vilka problem stötte du på?
Det var krångligt att felsöka mitt inloggningssystem och förbättra det, men det gick tillslut. Det var även svårt att komma på hur jag skulle göra så att man bara skulle kunna komma in på profilsidan om man var inloggad. Löste det med att jag skapade en variabel när man loggade in som tilldelades värdet på användarens ID. Sedan så jämför man det med alla ID:n i Users-databasen när man går in på profilsidan så att man ser att användaren verkligen existerar.

## Vad ska du göra nästa gång?
Jag ska fortsätta med att implementera profil-redigering.


# 07/03-19

## Vad har du gjort?
Jag har skapat inloggnings- och registreringssystemet.

## Vilka problem stötte du på?
Det var lite svårt att göra registreringsdelen av systemet eftersom jag inte har gjort det förut, men jag listade ut det till slut.

## Vad ska du göra nästa gång?
Jag ska börja med att försöka skapa ett felmeddelande ifall att någon försöker registera med samma användarnamn som någon annan, och sen tror jag att jag börjar på att skapa inläggssystemet.


# 28/02-19

## Vad har du gjort?
Jag hann inte med så mycket, eftersom Daniel Berg hade en presentation om gymnasieingenjörsutbildningen, men jag lyckades påbörja inloggningssystemet.

## Vilka problem stötte du på?
Idag så kan jag inte säga att jag stötte på några problem.

## Vad ska du göra nästa gång?
Jag ska fortsätta med inloggningssystemet.


# 21/02-19

## Vad har du gjort?
Jag har börjat att programmera. Jag gjorde layout-sidan och har börjat på startsidan.

## Vilka problem stötte du på?
Det var lite problem med att länka Css:n men det löste sig snabbt. Jag hade också problem med att göra så att en länk på en knapp sträckte sig över hela knappen och inte bara där texten fanns.

## Vad ska du göra nästa gång?
Jag ska fortsätta med startsidan och göra inloggningssystemet.


# 07/02-19

## Vad har du gjort?
Jag har skissat upp ER-diagram, sekvensdiagram och skisser för de flesta delsidor på hemsidan.

## Vilka problem stötte du på?
Det var lite krångligt att komma ihåg hur man gjorde ett ER-diagram, men när jag kom på det så gick det bra.

## Vad ska du göra nästa gång?
Jag ska börja programmera hemsidan.
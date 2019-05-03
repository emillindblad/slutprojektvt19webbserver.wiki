# 2019-05-03

## Vad har jag gjort idag?
### Validering
* Implementerat validering av text input. Kollar så att man åtminstone skriver ett tecken. Behöver utvecklas vidare. (Se issues)
* Börjat implementera validering av lösenordsbyte. Har en bugg i detta (Se issues)

## Vilka problem hade jag?
### Validering
Bugg som visar ett felmeddelande trots att man byter sitt lösenord korrekt

## Vad ska jag göra nästa gång?
* Få feedback och komplettera.
* Påbörja vidareutveckling.

# 2019-05-02

## Vad har jag gjort idag?
### Bilder
Man kan nu ladda upp bilder till nya nyhetsinlägg. Dessa ligger i en egen tabell i databasen, som sedan
länkas med inner join.

## Vilka problem hade jag?
### Inner join med sequel
Hade först problem med hur jag skulle göra min inner join och sedan hur jag skulle skriva detta i sequel

### Kontrollera filnamn
Vill kontrollera filmnamnen med regex med hittade inte hur jag skulle göra detta.

## Vad ska jag göra nästa gång?
* Små grejer som er och sekvensdiagram.
* Se över om det är något mer som ska göras innan inlämning
* Börja kolla på extra funktioner som rendering
* Jobba mer med att få upp på heroku.

# 2019-04-25

## Vad har jag gjort idag?
### Fixat med personalsidan
Man kan nu redigera och ta bort personal. Detta sker på samma sätt som med nyheterna.

## Vilka problem hade jag?
### Missat variabler
Återigen hade jag missat att ändra variabler på vissa ställen.

## Vad ska jag göra nästa gång?
* Börja kolla på hur jag ska rendera min statiska html.
* Börja jobba med bilder och verifiering av olika inputs.

# 2019-04-24

## Vad har jag gjort idag?
### Började med att lägga till en personalsida. 
Detta var väldigt enkelt då det följer
samma principer som nyhetssidan. Så det var bara att kopiera över den kod jag redan skrivit och
ändra lite variabler. 
### La till en titel text för varje delsida. 
### Fixade så att inlägg kan redigeras.
Detta kan sedan kopieras över till personaldelen.

## Vilka problem hade jag?
### Glömde byta variabelnamn eller route. 
När jag kopierade koden så hade jag glömt att byta variabelnamn på vissa 
ställen och även glömt byta routes.

## Vad ska jag göra nästa gång?
* Göra så att man kan ta bort och redigera personal.
* Kanske fixa med bilder.
* Börja kolla på hur jag ska rendera allt för att kunna implementera det till min andra webbsida.

# 2019-04-12 - 2019-04-15

## Vad har jag gjort idag?
* Fixat bugg med sequel och felmeddelande på loginsidan.
* Styleat nyhetssidan.
* Implementerat funktion för att ta bort inlägg.

## Vilka problem hade jag?
-

## Vad ska jag göra nästa gång?
* Göra klart nyhetssidan genom att implementera funktion 
för att redigera inlägg samt att kunna ha med bilder.
* Börja med personal sidan.

# 2019-04-11

## Vad har jag gjort idag?
* Fixat så att man kan ändra lösenordet.
* Felsökt sequel och felmeddelanden.

## Vilka problem hade jag?
* Får inte min sequel att funka när jag ska skapa nya inlägg.

## Vad ska jag göra nästa gång?
* Lösa problemet med sequel.

# 2019-04-07

## Vad har jag gjort idag?
* Börjat implementera sequel, bytt ut nästan alla mina gamla sqlite queries.

## Vilka problem hade jag?
* Behöver lära mig sequel syntax.
* Har ett problem där databasen inte uppdateras.

## Vad ska jag göra nästa gång?
* Felsöka problemet med uppdatering av databas.
* Helt implementera sequel.
* Fortsätta med nyhetssidan och formuläret.

# 2019-04-04

## Vad har jag gjort idag?
* Lite basic styling på nyhetsflödet.
* Implementerat funktion att göra nya inlägg.
* Löste problemet med rerun.
* Börjat kolla på en ORM.

## Vilka problem hade jag?
* Samma problem med rerun som tidigare, problemet var att servern inte startade om
när man gjorde redigeringar i database.rb. fixades genom att rerun kollar efter *.rb.

## Vad ska jag göra nästa gång?
* Implementera en ORM.
* Fortsätta med nyheter, bilder och verifiering.

# 2019-03-28

## Vad har jag gjort idag?
* Styleat om knappar och textfält.
* Fixat så att man kan ändra lösenordet.

## Vilka problem hade jag?
* Tror jag har något problem med rerun som gör att serven inte startas om med rätt version av filen när jag gjort
redigeringar. Löste sig genom att starta om manuellt. Känns dock inte som detta inte var orsaken till problemet.

## Vad ska jag göra nästa gång?
* Stylea nyhetsflödet.
* Implementera funktioner för att skapa och redigera nyheter.

# 2019-03-28

## Vad har jag gjort idag?
* Fixat så att sidebaren är statisk när man navigerar sidan. Endast det som behöver ändras uppdateras.
* Börjat med nyheter och ändra lösenord.

## Vilka problem hade jag?
* Hur jag skulle strukturea om koden när jag implementerat den statiska sidebaren.

## Vad ska jag göra nästa gång?
* Göra klart lösenords redigeraren.
* Stylea nyhetsflödet.
* Implementera funktioner för att skapa och redigera nyheter.

# 2019-03-25

## Vad har jag gjort idag?
* Lagt in logout knapp och navigering på dashboard.

## Vilka problem hade jag?
* Försökte göra lite fancy css transitions men det sket sig.

## Vad ska jag göra nästa gång?
* Börja implementera olika funktioner.

# 2019-03-22

## Vad har jag gjort idag?
* Fixat felmeddelande om man skrivit fel användarnamn/lösen.
* Lagt till secured routes.

## Vilka problem hade jag?
* Visste inte hur man skickade över olika funktioner till slim
detta löstes med "helpers".

## Vad ska jag göra nästa gång?
* Designa dashboraden.
* Börja implementera nyhetsfunktionen.

# 2019-03-21

## Vad har jag gjort idag?
* Skrivit på min projektplan.
* Skapat grundläggande filer och mappar.
* Implementerat loginsystem.
* Stylat login sidan.

## Vilka problem hade jag?
* Problem med session när man skriver in fel uppgifter.
* Css är jobbigt.

## Vad ska jag göra nästa gång?
* Skriva klart projektplan.
* Lägga till olika diagram.
* Börja med huvudfunktioner.

***

# YYYY-MM-DD

## Vad har jag gjort idag?

## Vilka problem hade jag?

## Vad ska jag göra nästa gång?
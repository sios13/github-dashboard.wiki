# Short system design report
I den här rapporten ska jag presentera min system design för att skapa en webbapplikation. Webbapplikationen ska fungera som en dashboard för Github där man ska kunna se sina organisationer och kunna blir notifierad vid olika händelser som händer i organisationerna.

## Arkitektur
I mitt val av arkitektur för att skapa denna webbapplikation övervägde jag några alternativ.

### Flerlagerstruktur
&plus; tydlig uppdelning mellan logik och presentation

&minus; komplexitet

### Micro services
&plus; när en micro service går ner kan webbplatsen fortfarande fungera som vanligt

&minus; kan vara långsamt (fördröjning när micro services ska prata med varandra)

### Serverless
&plus; enkelt att komma igång och behöver inte hantera serverinställningar  
&plus; relativt billigt (betala bara för tiden som en funktion körs)

&minus; relativt outvecklad arkitektur och många tjänster är i ”beta”

Jag har valt att använda mig av arkitekturen Serverless. Jag ser applikationen som ska skapas som relativt liten och därför tror jag att det hade passat bra att skapa några få funktioner i en molntjänst som agerar som server. Jag tror inte webbapplikationen som ska skapas är tillräckligt omfattande för att motivera en arkitektur med flera micro services eller att skapa en större och mer komplex monolit i en flerlagerstruktur.

## Server
På servern kommer jag att skapa funktioner som görs synliga utåt av ett API. Det finns flera tjänster som tillhandahåller tjänsten att bygga serverless-funktioner.

### Amazon Web Services
&plus; har stöd för javascript, nodejs  
&plus; är inte i ”beta”  
&plus; erbjuder databas

&minus; man kan inte installera dependencies genom npm (manuell uppladdning i zip-filer istället)

### Google Cloud Functions
&plus; har stöd för javascript, nodejs  
&plus; kan installera dependencies genom npm  
&plus; erbjuder databas

&minus; är i ”beta”

Överlag erbjuder Amazon Web Services och Google Cloud Functions relativt lika funktionalitet. Jag har valt att använda Amazon Web Services (AWS) eftersom denna tjänst inte är i ”beta” och är förhoppningsvis därför en mer stabilare och pålitligare tjänst.
För att kunna skicka notifikationer planerar jag spara användarnamn, organisationer och typer av notifikationer i en databas (databas erbjuds av både Amazon Web Services och Google Cloud Functions).

## Klient
Eftersom servern kommer fungera som ett API anser jag att det skulle passa bra att skapa en ”single page application” (SPA) istället för en “multi page application” (MPA). Webbapplikationen kan då kommunicera med APIet och anpassa sitt innehåll efter de JSON-filer som kommer att tillhandahållas av servern. Vid val av ramverk resonerade jag på följande sätt.

### Angular
&plus; Robust och utvecklas av Google

&minus; relativt hög inlärningskurva  
&minus; är ett ramverk som är bättre lämpat för större/full-stack applikationer

### React
&plus; relativt enkelt att komma igång  
&plus; bra för att skapa användargränssnitt (fungerar som ett bibliotek)

&minus; Inte lika stort community som Angular

Jag har valt att använda React eftersom det är enkelt att komma igång och eftersom React verkar mer lämpat för applikationen som ska skapas.


## Flöden
Webbapplikationen kommer att ha flera olika typer av flöden. Jag har identifierat tre olika typer av flöden som jag presenterar nedan.


### Autentisering
För att kunna läsa en användares organisationer från GitHub måste användaren autentisera sig mot GitHub och få en access token. Flödet för hur detta planeras gå till beskrivs i bilden nedan.

[[/images/authenticate2.png]]

### Hämta organisationer (huvudflöde)
När autentiseringen har skett kan en användare använda sin access_token för att hämta sina organisationer. Bilden nedan visar flödet för hur detta är tänkt att gå till. Samma flöde som visas i bilden kan även användas för att hämta annan information från Github, inte bara organisationer.

[[/images/flow.png]]

### Notifikationer (Webhooks, WebSocket)
Följande bild visar två flöden. Röd färg visar flödet för att spara notifikationsinställningar och blå färg visar flödet för hur Webhooks används för att skicka notifikationer till klient, messenger och slack.

[[/images/notifications2.png]]

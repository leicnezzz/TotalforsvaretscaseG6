# **Gruppenummer og studentnavn:**
Gruppe 6

Emma Moland Leiknes - emmaml@uia.no,
Kenny Minh Bui - kennymb@uia.no,
Lucas Fjeld - lucasf@uia.no,
Maya Noor Asad - mayana@uia.no,
Rebekka Boije - rebekkabo@uia.no,
Marcia Kristine Olsen - marciako@uia.no,

Kurskode og navn: IS-202-1 26H Programmeringsprosjekt

## Systemarkitektur

Paratus bruker ASP.NET Core MVC. Kontrollerne håndterer forespørsler, Razor-visningene viser skjema og oversikter, og tjenestene håndterer blant annet ressursmatching og tildeling. Repository-laget i `DataAccess` bruker EF Core til å lese og lagre data i MariaDB. Leaflet viser kartet, og Bootstrap brukes i grensesnittet.

ASP.NET Core Identity håndterer kontoer og innlogging. Rollepolicyer skiller private og offentlige aktører, og serveren sjekker eierskap ved handlinger på egne ressurser. POST-skjema beskyttes med antiforgery-token. EF Core og parameterisert SQL håndterer databaseverdier, og Razor og kartets tekstfelter viser brukerinnhold som tekst.

### Mappestruktur

Løsningen følger MVC-mønsteret: Models beskriver data, Views viser grensesnittet, og Controllers tar imot forespørsler og kobler de to sammen. ViewModels brukes for å sende data tilpasset visningen til viewene.

- `Areas/Offentlig` og `Areas/Privat`: Egne Controllers, Models og Views for offentlige og private aktører. `Offentlig` har også egne ViewModels.
- `Areas/Shared`: Delen som begge aktørtypene bruker. Her ligger blant annet `AccountController` for innlogging og registrering, `HomeController` for forsiden, de felles modellene (for eksempel `Bruker`, `Crisis` og `Resource`), den felles layouten `_Layout.cshtml` og en ViewComponent (`IncidentAlertViewComponent`).
- `DataAccess`: Kode som snakker med databasen. `AppDbContext` kobler Entity Framework Core og Identity til MariaDB, og repository-klassene (for eksempel `CrisisRepository` og `ResourceRepository`) leser og lagrer data.
- `Migrations`: Databaseendringer fra Entity Framework Core som bygger opp og endrer tabellene steg for steg.
- `Services`: Forretningslogikk i egne tjenesteklasser, for eksempel `ResourceAssignmentService`, `ResourceMatchingService` og `InboxService`.
- `wwwroot`: Statiske filer: CSS, JavaScript, bilder og bibliotekene Bootstrap, jQuery og Leaflet (kartet).
- `Totalforsvaret.AppHost`: Aspire-prosjektet som starter applikasjonen sammen med databasen.
- `Totalforsvaret.ServiceDefaults`: Felles oppsett for Aspire.
- `Totalforsvaret.Tests`: Automatiserte tester for controllere, modeller og innlogging.

## Oppstart med Docker og Aspire

Installer .NET 10 SDK, Docker Desktop og Visual Studio eller Rider med støtte for .NET 10 og Aspire.

1. Klon repoet og åpne `Totalforsvaret.slnx`.
2. Start Docker Desktop med Linux-containere.
3. Gjennomfør HTTPS-engangsoppsettet i [Oppstart.md](Oppstart.md).
4. Start `Totalforsvaret.AppHost` med profilen `https`. I Rider brukes en Aspire Host-kjørekonfigurasjon.
> [!NOTE] 
> Vent til MariaDB og webappen har startet. Åpne HTTPS-lenken for `totalforsvaret` i Aspire-dashboardet.


 Databasepassord, tilkobling og opprettelse av tabeller håndteres automatisk. Docker-volumet bevarer data mellom stopp og oppstart.

> [!TIP] 
> **Offentlig demokonto**
> - E-post `offentlig@example.com`
> - Passord `Passordet12345`

Velg innlogging for offentlig aktør. Privat konto opprettes gjennom «Opprett bruker».

Se [Oppstart.md](Oppstart.md) for alle kommandoer, Rider-oppsett, lagring og feilsøking.

## Bruk av applikasjonen

1. Opprett en privat konto. Registrer en tilgjengelig ressurs, velg plassering på kartet og lagre.
2. Logg inn med offentlig demokonto. Opprett et behov med en type som matcher ressursen, for eksempel transport for et kjøretøy.
3. Finn treffet i den offentlige oversikten og velg **Vurder ressurs** for å sende forespørselen.
4. Logg inn som den private ressurseieren. Åpne forespørselen i **Innboks** og velg **Godta**. Sjekk at statusen blir **Tildelt**.
5. Når ressursen er levert tilbake, åpner ressurseieren den samme samtalen i **Innboks** og velger **Frigi ressurs**. Tildelingen vises deretter som **Frigitt** i historikken.

Ressurseieren bekrefter at ressursen er tilbake. En offentlig aktør kan følge statusen i den offentlige innboksen. Offentlig eide ressurser frigis også av eieren, fra offentlig innboks.

> [!IMPORTANT]
> Den offentlige innboksen er en felles arbeidsflate for beredskapskoordinering. Offentlige aktører kan lese og svare i alle tildelingstråder. Private aktører kan bare lese og svare i tråder knyttet til egne ressurser. Godkjenning, avslag og frigivelse krever eierskap til ressursen.

## Gjennomførte tester

### Automatiserte tester
- **Mål:** Sjekke at logikken i applikasjonen fungerer som den skal, blant annet validering, innlogging, roller og tildelingsregler.
- **Logikk:** Testprosjektet kjøres med `dotnet test Totalforsvaret.Tests/Totalforsvaret.Tests.csproj`. Tilgangstesten sjekker at offentlige aktører deler trådene, og at private aktører bare får tilgang til egne tråder. Tjenestetestene sjekker blant annet at eieren kan frigi en tildelt ressurs, og at andre brukere avvises. GitHub Actions kjører også testprosjektet.
- **Resultat:** Siste lokale kjøring ga 127 beståtte tester.

### XSS-sjekk i ressursoversikten
- **Mål:** Sjekke at brukerinnhold ikke tolkes som HTML.
- **Logikk:** Vi registrerte en ressurs med navnet `<b>Karttest</b>`.
- **Resultat:** Oversikten viste HTML-taggene som vanlig tekst.

### Lagring av spesialtegn
- **Mål:** Sjekke at lagringen håndterer apostrofer.
- **Logikk:** Vi registrerte en ressurs med navnet `O'Brien transport`.
- **Resultat:** Apostrofen ble bevart i ressursoversikten.

### MariaDB 11.4 i isolert Docker-container
- **Mål:** Sjekke at statusendringer fra separate databasekontekster håndteres riktig.
- **Logikk:** Vi kjørte sjekken mot MariaDB 11.4 i en isolert Docker-container.
- **Resultat:** Et sent avslag overskrev ingen godkjenning. Da et behov ble avsluttet, ble ventende forespørsler avbrutt, og ressursen kunne forespørres på nytt.

### Docker-oppstart
- **Mål:** Sjekke at applikasjonen kan bygges og startes i Docker.
- **Logikk:** Vi bygde webappens image, startet webappen og MariaDB og kjørte migrasjonene mot en tom database.
- **Resultat:** Begge containere startet, og innlogging fungerte i en tidligere Windows-kjøring.

## Oppstartsflyt fra tom database 
Gruppen startet appen og MariaDB via Aspire og testet tildelingsflyten over HTTPS. I nettleseren bekreftet vi at den gamle tildelingen var frigitt, og at en ny forespørsel for samme ressurs sto som "Venter på svar."

> [!WARNING]
> En samlet gjennomkjøring i nettleseren med begge rollene, fra registrering til frigivelse, er foreløpig ikke dokumentert. Brukervennlighetstesting og oppstart på en ren maskin med Mac/Rider er foreløpig ikke verifisert.

## **Teknologistack** ##
- .Net / ASP.NET core MVC som webrammeverk
- Entity Framework Core for databasetilgang
- Leaflet.js for interaktiv kartfunksjonalitet
- .Net Aspire styrer flyten mellom applikasjonens tjenester i utvikling og kjøremiljø
- MariaDB 11.4 som database
- ASP.NET Core Identity for kontoer, innlogging og roller
- Bootstrap i grensesnittet
- Docker for containere til webappen og databasen

## **Sikkerhet** ##

- **SQL-injection:** Data leses og lagres med Entity Framework Core og parameterisert SQL. Brukerinput sendes som verdier og ikke som SQL-kode.
- **CSRF:** POST-skjema er beskyttet med antiforgery-token.
- **XSS:** Razor og kartets tekstfelter viser brukerinnhold som vanlig tekst. Vi testet dette ved å registrere en ressurs med navnet `<b>Karttest</b>`. HTML-taggene ble vist som tekst.
- **Tilgang:** Rollepolicyer skiller private og offentlige aktører, og serveren sjekker eierskap ved handlinger på egne ressurser.
- **Passordkrav:** Passord må inneholde minst 12 tegn og minst ett siffer.
- **Kontolåsing:** ASP.NET Core Identity er konfigurert med maksimalt 10 mislykkede innloggingsforsøk og en låsetid på 15 minutter.
- **Informasjonskapsler:** Autentiseringscookies er konfigurert med HttpOnly, Secure og SameSite Strict, samt en utløpstid på 30 minutter.
- **HTTPS:** Applikasjonen benytter HTTPS-omdirigering.



## **Bruk av KI** ##
Vi brukte KI som støtte i planleggingen for å forstå kravene og hvordan vi kunne oppfylle dem. Under utviklingen brukte vi KI til å få forslag til hvordan vi kunne skrive og strukturere deler av koden, forstå feilmeldinger og feilsøke problemer. Vi brukte også KI til å feilsøke HTTPS-oppsettet i Docker og til å formulere oppstartsveiledningen i README. Gruppen vurderte forslagene og hadde ansvar for arbeidet som ble levert.


## **Eksempler på KI-prompter** ##
Eksempler på prompter vi brukte (noen på engelsk og noen på norsk):

- "Jeg får ikke programmet til å kjøre lokalt etter jeg pullet og fetchet fra main. Hvordan skal jeg fikse dette?"
- "Ser denne kodeblokken korrekt ut?"
- "kan du gå igjennom denne pull requesten og se etter mulig regresjoner eller mulighet for forbedringer. Gjerne forklar koden der du ser det er hensiktsmessig."
- "I’m going to refactor my inbox code, this is what Claude suggested I do. Take this into consideration and go through my code and give me the best suggestion you want to do. Do not change anything. Give me a step-by-step instruction for everything and explain why."
- "Why won't my project trust localhost"
- "We have made the repository public so our teacher can review it, but want to continue to work on the code as a team. How would we do that?"

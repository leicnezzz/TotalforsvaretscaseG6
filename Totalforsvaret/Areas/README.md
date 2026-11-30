
# Aktørområder

- `Offentlig/Controllers`, `Offentlig/Models`, `Offentlig/ViewModels` og `Offentlig/Views`: behovsregistrering, krisehåndtering, profil og innboks for offentlig aktør.
- `Privat/Controllers`, `Privat/Models` og `Privat/Views`: ressursregistrering, ressursoversikt, dashboard, egenberedskap, profil og innboks for privat aktør.
- `Shared/Models`: delte domene- og databasemodeller, inkludert Resource, Category, Crisis og Bruker.
- `Shared/Controllers/HomeController.cs` og `Shared/Views/Home`: felles startsider, kart og personvern.
- `Shared/Controllers` og `Shared/Views`: felles kontrollere og visninger, blant annet for brukerregistrering og innlogging.
- `../Services`: delte tjenester og forretningslogikk, inkludert ressursmatching og ressurstildeling.
- `../DataAccess`: databasetilgang og repositories.
- `Shared/Views/Shared` og `../wwwroot`: delt layout og statiske filer.

Bruk `[Area("Offentlig")]` eller `[Area("Privat")]` på nye aktørspesifikke kontrollere og eksplisitt `asp-area` på lenker mellom områder. Områdene har egne ViewImports og ViewStart.

## Adresser

- `/Privat/Resource/Skjema`: visning av ressursregistreringsskjema (GET).
- `/Privat/Resource/Create`: registrering av ressurs (POST).
- `/Privat/Resource/Oversikt`: oversikt over egne ressurser (GET).
- `/Offentlig/Need/Create`: behovsregistrering.
- `/Behov`: alternativ adresse for behovsregistrering.
- `/Home/Skjema` og `/Need/Create`: kompatibilitetsruter definert i Program.cs.

## Tilgangskontroll

Mappeoppdelingen organiserer koden, men gir ikke i seg selv tilgangskontroll.

Tilgangskontroll håndteres gjennom ASP.NET Core Identity og autorisasjonspolicyer definert i Program.cs.

- `KunPrivat`: krever en autentisert bruker med brukertypen Privat.
- `KunOffentlig`: krever en autentisert bruker med brukertypen Offentlig.

Autorisasjonsattributter benyttes på kontrollere og handlinger for å begrense tilgang til beskyttet funksjonalitet.

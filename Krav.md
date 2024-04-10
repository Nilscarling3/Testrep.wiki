# **Insamlade krav än så länge**

- Automatiskt ha alla leads från Webscraper tillgängliga i Dolibarr varje måndag morgon kl. 9
- Leadlistan ska hämtas kl 01.00 natten inför måndag
- Integrationer till och från Dolibarr utvecklat i Java
- Leverans sker i form av källkod och Eclipse projekt
- Tidigare kunder ska finnas i kunddatabasen, inte tidigare leads. (Ungefär 1500)
- Leads som inte leder till affär raderas varje vecka från databasen.
- Leads som leder till affär görs om till kunder och sparas i kunddatabasen.
- Behöver någon form av “auditlead” där information om vem som gjort vad med olika leads loggas.
- Rollstyra. Kontrollera vilka roller som har tillgång till vilken information/funktioner (Benneth vill kunna ha mer funktioner ex. redigera användare samt dess roller exempelvis.)
- I denna PoC behövs bara information och funktioner gällande deras avdelning.
- Information får inte försvinna/raderas/bli korrupt. Viktigaste säkerheten enligt Benneth
- Systemet kommer aldrig ha fler än 150 användare.
- Systemet ska kunna ta emot fler integreringar i framtiden, vi ska bara testa ett fåtal funktioner. I nuläget har SAP mellan 50-60 integrationer.
- Vi ska anpassa systemet till de verksamhetsprocesser som avdelningen har i nuläget. Inte ändra deras arbetsprocesser för mycket. 
- Tydlig information kring alla kunder (Kundnamn, momsnummer, kundnummer, telefon, fax etc).
- Behöver kunna kommentera/anteckna varje kund/lead. Kommenteras ofta efter kontakt.
- Systemet ska köras på plats men ska kunna kopplas till via vpn.
- Status på leads. ex. inte kontaktad - kontaktad - väntar svar - hanterad. 

![image0](https://github.com/Nilscarling3/Testrep/assets/157025680/ada37f40-c91b-46c9-9d41-da9954e53ccb)

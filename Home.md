# Introduktion
WeatherAPI är en responsiv väderhemsida med sök funktion. Applikationen kan visa väder just nu eller en prognos över 4 dagar. Applikationen använder HTML, CSS, Javascript, fetch för API-anrop och manipulerar DOM:en för att visa resultatet på sidan. Målet är att hämta data från APIet genom sökfunktion. Datan renderas sedan dynamiskt i webbläsaren.

## Gjord med sammarbete med
| Namn  | Roll |
| ------------- | ------------- |
| Jack  | Teamleader, Javascript Dark/Light-mode & Hamburgarmeny  |
| Erica  | Javascript renderfunctions/Skiss, Grafiskprofil, Mockup  |
| Bianca| CSS  |
| Loke  | Html  |

## Skiss, Grafiskprofil och Mockup
https://www.figma.com/site/DrrRfJLF7PdUzGgJeqg8c8/Grafisk-Design-och-Mockup?node-id=0-1&t=UhsvmiD4IHNfPNv2-1

<img width="1122" height="551" alt="HOME-SKISS" src="https://github.com/user-attachments/assets/eae9df3f-ee48-466c-8ba8-79ab54879996" />
<img width="1122" height="551" alt="API-PAGE-SKISS" src="https://github.com/user-attachments/assets/22ac3753-555d-4c36-9def-00c9e7968df1" />
<img width="1122" height="551" alt="ABOUT-US-SKISS" src="https://github.com/user-attachments/assets/d2abe05e-cc7a-4f18-8dfe-c655177a0d08" />
<img width="1122" height="551" alt="CONTACT-US-SKISS" src="https://github.com/user-attachments/assets/b957edad-1bb5-4546-a9e2-7e4e8b5d9efb" />

***
<img width="1122" height="551" alt="GRAFISK-PROFIL" src="https://github.com/user-attachments/assets/d4bbc63f-28fb-4678-b5f8-4ad1103604ce" />

**Dark mode färger**

#232222 - general

#5d5e5e - footer

#104099 - nav

***
<img width="1122" height="551" alt="HOME-MOCKUP" src="https://github.com/user-attachments/assets/f0241213-ff67-4e88-9148-e9387795a894" />
<img width="1122" height="551" alt="API-MOCKUP" src="https://github.com/user-attachments/assets/65acfa35-3408-4f59-8c02-f7f03563b698" />
<img width="1122" height="552" alt="ABOUT-MOCKUP" src="https://github.com/user-attachments/assets/1965fbde-d91b-4e56-9c80-9e2112b4b461" />
<img width="1122" height="551" alt="CONTACT-MOCKUP" src="https://github.com/user-attachments/assets/5bf9a6f7-5c8a-48a5-928b-597a5bb6ff87" />


## Byggt med:

### APIer

[WeatherAPI- Current weather](https://openweathermap.org/api/one-call-3?collection=one_call_api_3.0)

[WeatherAPI- Forecast 4 days](https://openweathermap.org/forecast5?collection=current_forecast)

[WeatherAPI- GEOCoding for coordinates](https://openweathermap.org/api/geocoding-api?collection=other)


### Javascript - Renderfunctions
Renderingsfunktionerna ansvarar för att uppdatera sidan dynamiskt med väderdata. Ena funktionen visar aktuellt väder för den sökta staden och skriver ut värden som temperatur, luftfuktighet, vind och soluppgång/solnedgång. Den andra funktionen visar en enklare prognos genom att välja ut flera datapunkter från API:et och rendera dem som separata sektioner/kort. Med hjälp av en APIrequest funktion och en annan funktion som returnerade ett object med korrekt API data endpoints som skulle renderas i DOMen.

### Javascript - Hamburgarmeny & Dark/Light-mode (Jacks del)
Jag ansvarade för att implementera dark/light-mode funktionalitet på webbplatsen. Detta inkluderade att skapa en växlingsknapp som låter användare byta mellan olika teman samt att säkerställa att temat tillämpas korrekt i hela gränssnittet. I det här fallet blev det ljust och mörkt tema, då användare med försämrad syn eller ljuskänslighet ska ha möjlighet att ändra till ett mer bekvämt tema på hemsidan. Jag utvecklade också en hamburgermeny som kan expandera och kollapsa navigationslänkar för bättre användbarhet på mindre skärmar. Allt detta byggdes med hjälp av html, css och javascript-kod, vilka är essentiella för att utveckla sådana funktionaliteter. 

### Lokes del
Jag jobbade med all generell html och har bland annat gjort search-baren för API sidan. 
Jag la även till texten och länkarna i footern, som går till deras respektive hemsida för vi har ju inga riktiga konton på dem för detta.
Jag använde mig av font awesome för ikonerna, för dem är simpla och ser bra ut och la dem i footern, vilket är väldigt vanligt på många hemsidor.

### En liten beskrivning på hur WeatherApp hemsidan är designad
Hemsidan innehåller 4 sidor vilket är Home, Api, About, Contact. Dessa hemsidor har blivit designade med hjälp av CSS. I home sidan finns det en Animation på check weather knappen som tar en vidare till Api sidan. I Api sidan finns det en sökmotor som man kan andvända sig av för att se väder information i olika städer. Det finns även en knapp för att se väder prognos och aktuell information on vädret alltså den nyaste uppdateringen som kommit ut. I footern finns det en knapp på About och Api sidan som det står Top på, denna knappen kan man andvända för att scrolla upp på hemsidan. Efter att man scrollat ner.

## Säkerhet / API-nyckel

Om du publicerar repot: undvik att committa din riktiga API-nyckel. En bättre lösning är att lägga API-anrop bakom en egen backend eller använda miljövariabler i en byggmiljö.

## Användning

1. Skriv in en stad i sökfältet.
2. Klicka på knappen för att visa:
   - **Current** (aktuellt väder), eller
   - **Forecast** (prognos)

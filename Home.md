Welcome to the slutprojektvt19webbserver wiki!

##2019-03-28
Fixade login systemet helt och hållet och fixade så man kan göra posts samt se dem utan att vara inloggad och som inloggad. 
Allting fungerar än så länge. Nästa steg är att kunna posta bilder och videor med en beskrivande text samt ha möjligheten att kommentera och gilla dessa som användare.

##2019-04-04
Inga skillnader i koden eller nya funktioner på webbsidan utan började skriva på projektplanen som inte var skriven tidigare. Lagt upp hur min vision för webbsidan ser ut samt vilka funktioner som planeras att vara tillgängliga på webbsidan. Började gå igenom de filer och mappar jag använder samt vilka funktioner de har. Till en början arbetade jag med kodningen för att posta bilder som användare, vilket jag fortfarande inte är helt säker på hur jag skall göra, googlade lösningar och kan ha kommit fram till en eventuell lösning innan David kom fram och skällde på projektplanen. Nästa gång skall projektplanen skrivas färdigt för tillfället, d.v.s. Gå igenom resterande filer och mappar jag använder samt gör ett ER-diagram. Blir det klart i tid skall jag även försöka skapa en utloggningsknapp samt (om det finns tid över) fortsätta med kodningen för att implementera bilder som användare i sina posts. 

##2019-04-11
Användare kan nu lägga upp bilder som är synliga för alla användare tillsammans med sina inlägg. Tog lite hjälp men lyckas lagra bilderna i public under img mappen, än så länge tror jag endast jpg filer går att lägga ut. Fixat så att bildnamnen är randomisade vilket gör att användare kan lägga ut bilder där de har döpt bilden till samma namn. Går även att logga ut.  Började arbeta på ett like respektive dislike system och skall fortsätta med det nästa gång, om tid finns över skall jag även försöka fixa så att det går att se vilken användare som har publicerat inläggen. Fortfarande inte klar med ER-diagrammet men fixar det innan nästa lektion förhoppningsvis.

##2019-04-25
Efter jobbande under hela lovet samt hela lektionen, fungerar äntligen like och dislike knapparna som de ska. Använt google för att använda update funktionen på rätt sätt och har även fixat så det står vilken användare som är inloggad. Nästa gång siktar jag på att kunna redigera och ändra användarnamn respektive lösenord och göra färdigt ER-diagrammet.

##2019-05-02
Arbetade med authorization i allmänhet och lyckades lösa en delete knapp som endast dyker upp för de posts man själv har lagt upp. Lyckades dessutom göra så att appen inte kraschar om användaren INTE är inloggad med en before loop och en error 404 loop, men om man är inloggad går det fortfarande att krascha hemsidan. Sökt på google för att komma fram till hur man använder delete statements. Tills imorgon behöver jag fixa så att sidan inte går att krascha vare sig man är inloggad eller inte. 
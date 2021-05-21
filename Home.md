Welcome to the slutprojektWSP21 wiki!

# Loggbok

## Dag 1
Idag gjorde jag ett ER diagram och började göra databasen. Ingenting har riktigt varit ett problem och jag har inte kört fast

## dag 2
Idag började jag koda hemsidan. Då olika användare är en central del av min idé så börjar jag med att göra en login och registrering så jag kan ha flera användare. Inte mycket problem idag heller då jag kunde använda kod från tidigare project

## dag 3
Börjar med lägg till en vän fuktionaliteten idag. Skapar mer problem än vad jag förväntade mig. Slim filer var inte ett så stor problem men min databas var inte tillräckligt. Fick stora problem med hur jag hanterade datan inom min databas. Fick errors om att en viss data typ inte kan visa och inte läggas till.

## dag 4
Fixade hela friends systemet. Hittade problemet och lösningen till förra gångens problem. Problemet var att jag inte använde results_as_hash på ett bra sätt. Jag la även till lägg friend funktionen igen och la ihop den med show friends på förstasidan och fixade så att databasen kunde fungera ihop med hemsidan

## dag 5 
Har gjort en Model.rb. Gjorde om alla sql saker till funktioner i en model.rb fil som man sedan referarar till. Fix ett problem med att inga resultat blev returnade som hashet utan som arrays. Fixade det sedan.Felet var att jag inte fick results som hashes utan som array. Fixen var att flytta upp result_as_hash

## dag 6 
Tog bort gamla kommentarer, Gjorde lite undantags handering kring friends och grupper. La in det första bland admin funktionerna. Gjorde så man kan lämna grupper och ta bort vänner. Det finns lit buggar här och var men tror dom berode på saker i databasen som fanns kvar sen innan som ska tas bort.

## dag 7 
Har lagt in hela admin sidan och undantagshantering på addfriend och addgroup. Det hela gick felfritt och utan problem. Har även börjat med att ha undantagshantering i funktionerna istället för i app.rb då de många gånger är samma undantagshantering som krävs.

## Dag 8
Har fixat buggar som fanns i admin. Tydligen så hade jag fel dag 7 när jag sa att allt gick felfritt. Problemet var att jag hade skrivit fel i model.rb i en av fuktionerna jag har där. Med det fixat så gjorde jag produktbeskrivning och börjat installerat yardoc. 

## Dag 9 
Det fanns buggar när det kom till admins förmåga att ta bort användare och grupper som jag fixade. La även till yardoc och la kommentarer på allt så nu uppdateras dokumentationen automatiskt.

## Dag 10 
Idag har jag arbetat med att döpa om routes enligt RESTFUL routes. Det tog en liten stund att förstå hur RESTFUL routes fungerade men jag tror att jag kom fram till rätt sätt att namnge routesen. Det blev i vilket fall mycket lättare att förstå vad som pågick i varje route. Jag uppdaterade även ER-diagramet. 

## Dag 11
Idag så började jag trassla med ett before-block som skulle se till att man inte kunde komma in på några undersidor om man inte var inloggad. Jag stötte på rätt många problem med detta, men till slut så löste jag det. Problemet var att min css omdirigerade routesen till css/css.css istället för /x vilket ställde till problem för request.path_info. Jag tog bort css linken och då fungerade allt.

## Dag 12
Bytte namn på filerna så att dom matchade RESTFUL routes

## Dag 13
Jag har spenderat ca 3 timmar på att få en cooldown att fungera. Första 2 timmarna så försökte jag att använda -wait(1) i slim filen, men detta ledde bara till att det tog längre tid för hemsidan att ladda in så användaren fick aldrig veta vad som var fel. Efter att ha trilskats med detta i någon timma började jag istället att kolla på om man kan använda javascripts alert funktion för att visa till användaren att dom behöver vänta mellan inloggningarna. Stötte på samma problem igen med rubys wait funktion så jag gick och fick hjälp av Zoé. Hennes lösning på problemet var väldigt smart. Om användaren hade försökt logga in på mindre än 10s så uppdaterades ett par sessions vilket med hjälp av en if sats i slim filen visade ett meddelande. Med denna metoden så undviker man hela wait opperationen vilket var mitt stora problem. Det jag la till var att om session[:lastlogin] == nil så gör man om den till Time.now-15 vilket säkerhetsställer att man alltid får logga in första gången man laddar in sidan. 

## Dag 14
Rätt stavning.

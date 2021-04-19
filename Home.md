Welcome to the slutprojektWSP21 wiki!

Loggbok

Dag 1
Idag gjorde jag ett ER diagram och började göra databasen. Ingenting har riktigt varit ett problem och jag har inte kört fast

dag 2
Idag började jag koda hemsidan. Då olika användare är en central del av min idé så börjar jag med att göra en login och registrering så jag kan ha flera användare. Inte mycket problem idag heller då jag kunde använda kod från tidigare project

dag 3
Börjar med lägg till en vän fuktionaliteten idag. Skapar mer problem än vad jag förväntade mig. Slim filer var inte ett så stor problem men min databas var inte tillräckligt. Fick stora problem med hur jag hanterade datan inom min databas. Fick errors om att en viss data typ inte kan visa och inte läggas till.

dag 4
Fixade hela friends systemet. Hittade problemet och lösningen till förra gångens problem. Problemet var att jag inte använde results_as_hash på ett bra sätt. Jag la även till lägg friend funktionen igen och la ihop den med show friends på förstasidan och fixade så att databasen kunde fungera ihop med hemsidan

dag 5 
Har gjort en Model.rb. Gjorde om alla sql saker till funktioner i en model.rb fil som man sedan referarar till. Fix ett problem med att inga resultat blev returnade som hashet utan som arrays. Fixade det sedan.Felet var att jag inte fick results som hashes utan som array. Fixen var att flytta upp result_as_hash

dag 6 
Tog bort gamla kommentarer, Gjorde lite undantags handering kring friends och grupper. La in det första bland admin funktionerna. Gjorde så man kan lämna grupper och ta bort vänner. Det finns lit buggar här och var men tror dom berode på saker i databasen som fanns kvar sen innan som ska tas bort.

dag 7 
Har lagt in hela admin sidan och undantagshantering på addfriend och addgroup. Det hela gick felfritt och utan problem. Har även börjat med att ha undantagshantering i funktionerna istället för i app.rb då de många gånger är samma undantagshantering som krävs.

Dag 8
Har fixat buggar som fanns i admin. Tydligen så hade jag fel dag 7 när jag sa att allt gick felfritt. Problemet var att jag hade skrivit fel i model.rb i en av fuktionerna jag har där. Med det fixat så gjorde jag produktbeskrivning och börjat installerat yardoc. 

Dag 9 
Det fanns buggar när det kom till admins förmåga att ta bort användare och grupper som jag fixade. La även till yardoc och la kommentarer på allt

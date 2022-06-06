# **Sezione Introduttiva**
##  **Project Idea**
MoneyGenius è un servizio che consente a un utente di poter registrare, monitorare e tenere traccia delle proprie uscite monetarie con l’obiettivo di risparmiare. Questo è possibile tramite l’impostazione iniziale di un budget mensile che l’utente prevede di non sforare. L’utente potrà creare delle categorie di spesa (es. trasporti, sport, altro) a cui assegnare una parte del budget. L’applicazione in più è pensata per gruppi di persone che vogliono poter condividere le spese comuni (es. sapone, sale, abbonamento a Netflix). Sarà quindi possibile registrare spese di gruppo, che il sistema autonomamente dividerà tra i partecipanti. 
Il sistema genererà dei resoconti mensili in modo da fornire all’utente un quadro generale delle proprie spese. Inoltre, basandosi sulle spese effettuate dall’inizio del mese verrà data una previsione sul totale speso a fine mese. 
Alcune funzionalità extra che fornirà il servizio sono una bacheca in cui ogni utente può affiggere una nota da mostrare al resto del gruppo e un’area dedicata alla ripartizione dei lavori domestici (che il gruppo deve impostare).

## **Team Members**
* Alessandro Colombo (209681) - [AlessandroColomboUnitn](https://github.com/AlessandroColomboUnitn)
* Mattia Guerzoni (209471) - [mguerzoni](https://github.com/mguerzoni)
* Mattia Rampazzo (211284) - [mattia-rampazzo](https://github.com/mattia-rampazzo)

## **Link Utili**
* [Github repository](https://github.com/AlessandroColomboUnitn/MoneyGenius)
* [Apiary documentation](https://alessandrocolombounitn.docs.apiary.io/#reference)
* [Heroku](https://moneygenius.herokuapp.com/)



# **Sezione Generale**

## **Organizzazione Repository**
La repository è stata divisa in due parti: una di frontend e una di backend:
- Per quanto riguarda il frontend la directory di riferimento è "_static_" dove sono presenti i file .html e la cartella "_script_" contenente il codice JavaScript. I file sono stati modulati per garantire una migliore leggibilità. 
- La directory di riferimento del backend è invece "_app_". La gestione delle routes è contenuta nel file "_app/app.js_" mentre le RESTFUL APIs sono divise nelle cartelle "_app/api/v1/_" (contenente la prima versione delle API) e "_app/api/v2/_" (contenente la seconda versione aggiornata).
- Tutti i file di testing sono presenti nella directory "_app/api/v2/_".

## **Branching strategy**
La strategia di branching adottata dal nostro gruppo è quella del _feature branch workflow_. Abbiamo ritenuto questa essere la scelta migliore in quanto garantisce efficienza e indipendenza tra i vari branch ed il fatto che come gruppo non abbiamo molta esperienza con git per adottare strategie più complesse.

## **Definition of Done**
Una user story verrà considerata "done" se rispetterà i seguenti canoni:
- Sono soddisfatti i criteri di accettazione della user story
- Il codice è commentato in maniera adeguata, i commenti sono visionati ed accettati dagli altri membri.
- Il codice è stato testato adeguatamente, anche per i diversi casi limite.
- Il codice è stato controllato e approvato dagli altri membri del team.
- La documentazione è stata scritta e revisionata dagli altri membri del team.
- Il codice è stato integrato nel branch principale della repository GitHub.

## **Product Backlog**
[Product Backlog](https://docs.google.com/document/d/e/2PACX-1vS32Nsj-cN9a5ei1sRcbKPc0ogD7BvuCtT2lVrv4O6I_2fSYLPS5rq_pYZWb_qWODuNCr2ma6JTJDEk/pub)

# **Sezione Sprint #1**
## **Sprint Goal** 
Implementazione delle principali funzionalità nella sezione utente singolo. Alla fine di questo sprint l'utente potrà: loggarsi al servizio, impostare il budget mensile, registrare le uscite, creare ed eliminare categorie, assegnare le categorie alle uscite, assegnare parte del budget ad una categoria, visualizzare il budget speso e il budget rimanente (sia totale che per categoria).

## **Sprint Backlog**
[Sprint Backlog](https://docs.google.com/spreadsheets/d/e/2PACX-1vTXl2nhrqFIQHmIPoShf2VIToxwboF9ydi7P1KFmfr3gftjTAVO2Mv9H1RgVJFDkiStRdO01-Pc2nZo/pubhtml)

## **Testing Table**
[Testing Table](https://docs.google.com/spreadsheets/d/e/2PACX-1vR3aR_HqMzl2B5MsGdo-YLIOICZQg4V6jxcoenPc_otEwSoZOsJyOw2D8rPYlAnD-M7gAtxkRAdk7Al/pubhtml)

## **Sprint review e retrospective**
Durante questo primo sprint abbiamo incontrato diverse difficoltà, le quali sono legate principalmente al fatto che tutti i membri del nostro gruppo avevano poca o nessuna familiarità con le tecnologie e i framework adottati nello sviluppo del progetto. Questo è evidenziato in maniera particolare nel fatto che il numero di ore richiesto per lo sviluppo delle funzionalità di questo sprint è stato sottostimato, in quanto, soprattutto nei primi giorni, molto tempo è stato impiegato per studiare e cercare di capire il funzionamento di questi nuovi strumenti. Alla luce di tutto ciò possiamo dire che per il prossimo sprint dovremmo essere in grado di riuscire a determinare in maniera più precisa il numero di ore da assegnare a ogni singolo task e che grazie alle competenze acquisite lo sviluppo di codice dovrebbe risultare più veloce.

## **Product Backlog Refinement**
Durante lo sviluppo delle funzionalità del primo sprint è emersa la necessità di aggiungere due nuove user story:
- _Eliminare una spesa_ che consente ad un utente di rimuovere una spesa che non è più interessato a tenere salvata.
- _Modificare budget_ che consente ad un utente di modificare il budget che ha impostato in precedenza.# **Sezione Sprint #1**
## **Sprint Goal** 
Implementazione delle principali funzionalità nella sezione utente singolo. Alla fine di questo sprint l'utente potrà: loggarsi al servizio, impostare il budget mensile, registrare le uscite, creare ed eliminare categorie, assegnare le categorie alle uscite, assegnare parte del budget ad una categoria, visualizzare il budget speso e il budget rimanente (sia totale che per categoria).

## **Sprint Backlog**
[Sprint Backlog](https://docs.google.com/spreadsheets/d/e/2PACX-1vTXl2nhrqFIQHmIPoShf2VIToxwboF9ydi7P1KFmfr3gftjTAVO2Mv9H1RgVJFDkiStRdO01-Pc2nZo/pubhtml)

## **Testing Table**
[Testing Table](https://docs.google.com/spreadsheets/d/e/2PACX-1vR3aR_HqMzl2B5MsGdo-YLIOICZQg4V6jxcoenPc_otEwSoZOsJyOw2D8rPYlAnD-M7gAtxkRAdk7Al/pubhtml)

## **Sprint review e retrospective**
Durante questo primo sprint abbiamo incontrato diverse difficoltà, le quali sono legate principalmente al fatto che tutti i membri del nostro gruppo avevano poca o nessuna familiarità con le tecnologie e i framework adottati nello sviluppo del progetto. Questo è evidenziato in maniera particolare nel fatto che il numero di ore richiesto per lo sviluppo delle funzionalità di questo sprint è stato sottostimato, in quanto, soprattutto nei primi giorni, molto tempo è stato impiegato per studiare e cercare di capire il funzionamento di questi nuovi strumenti. Alla luce di tutto ciò possiamo dire che per il prossimo sprint dovremmo essere in grado di riuscire a determinare in maniera più precisa il numero di ore da assegnare a ogni singolo task e che grazie alle competenze acquisite lo sviluppo di codice dovrebbe risultare più veloce.

## **Product Backlog Refinement**
Durante lo sviluppo delle funzionalità del primo sprint è emersa la necessità di aggiungere due nuove user story:
- _Eliminare una spesa_ che consente ad un utente di rimuovere una spesa che non è più interessato a tenere salvata.
- _Modificare budget_ che consente ad un utente di modificare il budget che ha impostato in precedenza.

# **Sezione Sprint #2**
## **Sprint Goal**
Implementazione delle principali funzionalità della sezione gruppo. Alla fine di questo sprint l'utente potrà: creare un gruppo, invitare un utente e accettare un invito. Inoltre i membri facenti parte di un gruppo avranno la possibilità di registrare spese comuni e saldare eventuali debiti relativi alle spese.

## **Sprint Planning**
Durante lo sprint planning meeting abbiamo deciso di includere meno user stories rispetto allo sprint #1 poichè ci siamo accorti che a causa del carico di lavoro troppo elevato non siamo riusciti a consegnare un prodotto di qualità. Abbiamo quindi pensato di dedicare la prima parte dello sprint #2 al raffinamento del lavoro svolto nel primo sprint.
Nella nostra scelta è stata rilevante anche la considerazione di eventuali problematiche derivanti dalle fasi di testing e deploy, introdotte in questo sprint.

## **Sprint Backlog**
[Sprint Backlog](https://docs.google.com/spreadsheets/d/e/2PACX-1vRpVyZ0ituuqDZoLTBlfGoLA_WQinWjJ-ESLo-42sH0DygJDlqO_p-tBgxEl8-9O6KWRBZbJ9jOOgiJ/pubhtml)

## **Test cases**
[Test cases](https://docs.google.com/spreadsheets/d/e/2PACX-1vR3aR_HqMzl2B5MsGdo-YLIOICZQg4V6jxcoenPc_otEwSoZOsJyOw2D8rPYlAnD-M7gAtxkRAdk7Al/pubhtml)

## **Sprint review e retrospective**
Durante questo primo sprint abbiamo incontrato diverse difficoltà, le quali sono legate principalmente al fatto che tutti i membri del nostro gruppo avevano poca o nessuna familiarità con le tecnologie e i framework adottati nello sviluppo del progetto. Questo è evidenziato in maniera particolare nel fatto che il numero di ore richiesto per lo sviluppo delle funzionalità di questo sprint è stato sottostimato, in quanto, soprattutto nei primi giorni, molto tempo è stato impiegato per studiare e cercare di capire il funzionamento di questi nuovi strumenti. Alla luce di tutto ciò possiamo dire che per il prossimo sprint dovremmo essere in grado di riuscire a determinare in maniera più precisa il numero di ore da assegnare a ogni singolo task e che grazie alle competenze acquisite lo sviluppo di codice dovrebbe risultare più veloce.

## **Product Backlog Refinement**
Durante lo sviluppo delle funzionalità del primo sprint è emersa la necessità di aggiungere due nuove user story:
- _Eliminare una spesa_ che consente ad un utente di rimuovere una spesa che non è più interessato a tenere salvata.
- _Modificare budget_ che consente ad un utente di modificare il budget che ha impostato in precedenza.# **Sezione Sprint #1**
## **Sprint Goal** 
Implementazione delle principali funzionalità nella sezione utente singolo. Alla fine di questo sprint l'utente potrà: loggarsi al servizio, impostare il budget mensile, registrare le uscite, creare ed eliminare categorie, assegnare le categorie alle uscite, assegnare parte del budget ad una categoria, visualizzare il budget speso e il budget rimanente (sia totale che per categoria).

## **Sprint Backlog**
[Sprint Backlog](https://docs.google.com/spreadsheets/d/e/2PACX-1vTXl2nhrqFIQHmIPoShf2VIToxwboF9ydi7P1KFmfr3gftjTAVO2Mv9H1RgVJFDkiStRdO01-Pc2nZo/pubhtml)

## **Testing Table**
[Testing Table](https://docs.google.com/spreadsheets/d/e/2PACX-1vR3aR_HqMzl2B5MsGdo-YLIOICZQg4V6jxcoenPc_otEwSoZOsJyOw2D8rPYlAnD-M7gAtxkRAdk7Al/pubhtml)

## **Sprint review**
Nelle discussioni dei daily meeting è emersa sempre più la necessità di modificare l'assegnazione delle tasks per accelerare lo sviluppo del progetto in vista dell'avvicinarsi alla deadline. Per questo motivo abbiamo assegnato a [AlessandroColomboUnitn](https://github.com/AlessandroColomboUnitn) l'intera parte di testing e deploy, mentre [mattia-rampazzo](https://github.com/mattia-rampazzo) si è concentrato nello sviluppo della UI delle ultime funzionalità.

## **Product Backlog Refinement**
Durante lo sviluppo delle funzionalità del secondo sprint è emersa la necessità di aggiungere le seguenti user story al product backlog:
- _Modificare una spesa_ che consente ad un utente di modificare una spesa.
- _Modificare una categoria_ che consente ad un utente di modificare una categoria.
- _Rifiutare un un invito_ che consente ad un utente di rifiutare un invito a partecipare a un gruppo.

## **Sprint retrospective**

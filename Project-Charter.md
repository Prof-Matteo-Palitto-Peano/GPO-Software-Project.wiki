# Idea (Azienda Committente)
Lo scopo del sistema di gestione dei voli online è facilitare la gestione dei voli e creare un'applicazione conveniente e facile da usare per i passeggeri, fornendo la possibilita' di acquistare i biglietti aerei da **chiosco**. 

Il sistema si basa su un database relazionale con le sue funzioni di gestione e prenotazione del volo. Avremo un server di database che supporta centinaia delle principali città del mondo e migliaia di voli della compagnia aerea. Soprattutto, speriamo di offrire un'esperienza conveniente per l'utente, intuitiva e facile da usare, insieme ai migliori prezzi disponibili.

Inoltre la lista dei passeggeri di ogni volo potra' essere disponibile agli assistenti di volo che dovranno assicurarsi che tutti i passeggeri siano imbarcati.

# Risultati attesi (Azienda Committente)
Visto che operiamo in tanti aereoporti sparsi per il mondo, ogni aereoporto dovra' offrire dei chioschi per l'aquisto dei biglietti. Naturalmente piu' e' grande l'aereoporto piu' chioschi dovranno essere installati.
Ci sara' un chiosco per l'assistente di volo al GATE che fornira' la lista dei passeggieri del volo.

Il sistema dovra' essere semplice da aggiornare con nuovi voli e intuitivo da usare.
E' importante che il sistema sia molto affidabile.

Dovra' essere fornita una documentazione completa di tutte le funzionalita' (User Manual, Admin Manual, e il manuale per l'assistente di volo). Le istruzioni dovranno comprendere le modalita' di installazione dei vari componenti.

# Obiettivi/Specifiche
1. Acquisto biglietti da Chiosco
   1. clienti della compagnia dovranno poter comprare i biglietti da chiosco presente ad areoporto
      1. il chiosco fornira' una lista di citta' raggiungibili (direttamente o indirettamente)
         1. la lista dovra' essere presentata in ordine alfabetico
      2. il chiosco dovra' richiedere la selezione della data di partenza 
      3. una volta selezionata la citta' e la data il chiosco dovra' fornire la lista dei voli disponibili
         1. la lista dovra' essere ordinata per orario di partenza
         2. se volo indiretto dovra' visualizzare gli eventuali scali con i tempi di attesa per ogni scalo
         3. dovra' visualizzare il tempo da partenza a destinazione per ogni volo disponibile
         4. dovra' visualizzare il costo per ogni volo disponibile
         5. dovra' visualizzare il numero di posti disponibili(non ancora occupati) per ogni volo
         6. dovra' visualizzare il numero di volo per ogni tratta
         6. nel caso un volo sia FULL dovra' essere evidenziato in rosso e non selezionabile
      4. il cliente dovra' selezionare il volo di interesse e la quantita' di posti desiderata
      5. il cliente verra' guidato nella procedura di acquisto biglietto/i
         1. inserire nome, cognome, codice fiscale
         2. selezionare metodo di pagamento (PayPal o Carta di Credito)
         3. inserire i dati per il pagamento (Paypal o CC)
         4. fornire schermata con riepilogo ordine biglietto/i
         5. stampa biglietti con opzione di inviare biglietto per email (inserendo indirizzo email)
         6. ad ogni schermata sara' sempre possibile ritornare a schermata precedente oppure abbandonare l'operzione
2. Dovra' fornire strumenti per l'assistente di volo
   1. dovra' chiedere credenziali per entrare nell'area riservata
   2. visualizzare il profilo (email, credenziali)
   3. editare profilo
   4. Generare la lista dei passeggieri
      1. selezione volo 
         1. da lista di citta' di destinazione (vedi selezione volo per clienti)
         2. inserendo il Nro volo
      2. stampa e/o invia email lista passaggeri 
2. Dovra' fornire strumenti per la gestione dei voli
   1. dovra' chiedere credenziali per entrare nell'area riservata
   2. visualizzare il profilo (email, credenziali)
   3. editare profilo
   4. Gestire i voli
      1. inserire/rimuovere/rinominare citta'
         1. selezionare citta' da lista alfabetica o crearne una nuova
         2. editare nome o rimuovere citta (con una x a finaco)


# Attori Principali e loro ruolo (STAKEHOLDERs)
* Project Manager - TUTTI i componenti della azienda SoftWare
* Cliente - Azienda Volo Srl
* sviluppatori - TUTTI i componenti della azienda SoftWare
* Autori Documentazione - TUTT i componenti della azienda SoftWare
* Utenti - Persone che acquistano i biglietti, amministratore sistema, assistenti di volo, installatori
* Altri - Aereoporti che ospiteranno i chioschi

## Ambito
Il vincolo principale per l'azienda cliente e' la qualita' del prodotto finale.
Per poter ottenere un lavoro di qualita' saranno molto importanti i test che verranno eseguiti, il peer review del codice e la corretta documentazione del progetto.

Inoltre dovra' essere dedicata particolare attenzione alla GUI che dovra' rendere le varie operazioni degli ute nti del sistema semplice e intuitivo.

Per non incorrere a insoddisfazioni dell'azienda cliente, verra' richiesta una approvazione della GUI.

Saranno comprese le dimostrazioni all'azienda cliente del sistema a compimento di ogni fase dello sviluppo del sistema.

1. Amministrazione (gestione dei voli)
2. Acquisto biglietto
3. assistente di volo

Verranno fornite all'azienda cliente la documentazione per loro revisione durante le varie fasi di sviluppo
1. Admin Manual
2. User Manual
3. Stewart Manual
4. Installation Manual

Sara' compito dell'azienda cliente di fornire eventuali vincoli di realizzazione che gli aereoporti potrebbero richiedere.
### WBS
![image](https://user-images.githubusercontent.com/56297329/76147526-7ce90780-609d-11ea-86cf-c26b2fd53a6b.png)

## Procedure di verifica dell'avanzamento dei lavori
Si identificano le seguenti MILE STONE:

1. Definizione richiesta cliete
2. Project Charter
3. Contratto
4. Selezione team di sviluppo
5. HLD Document
6. Definizione Test di Sistema
7. Manuali utenti/amministratore/steward
8. LLD Document
9. Definizione Test funzionali
10. Revisione LLD/Manuali
11. Revisione codice/risultati test funzionali
12. Revisione test di Sistema
13. Manuale di installazione
14. Revisione Manuale di installazione
15. Dimostrazione cliente
16. Formazione amministratore e installatori
17. Installzione on site
18. Consegna con dimostrazione 1mo areoporto

## Analisi Risorse
In totale saranno disponibili 3 persone, ogni persona (Rossi, Bianchi, Verdi) avra' piu' ruoli durante il corso dello sviluppo.

1. Tech Manager (Rossi)
2. Project Manager (Bianchi)
3. Lead Designer (Verdi)
4. 3x Sviluppatori codice/Manuali (Rossi, Bianchi, Verdi)

Saranno necessari 3x PC, uno per ogni sviluppatore

### Matrice delle Resposnibilta' (RACI)
![image](https://user-images.githubusercontent.com/56297329/76639399-579d4300-654e-11ea-8865-20ccca56c2d1.png)

## Pianificazione temporale
![image](https://user-images.githubusercontent.com/56297329/76634134-2587e300-6546-11ea-8006-69e605960ce2.png)

## Analisi dei rischi
1. Problemi tecnici (sostituzione PC)
2. Problemi di salute (malattia sviluppatori)
3. Calamita' naturali (corona virus)
4. Inesperienza team di sviluppo

## Analisi dei costi
### Costi Diretti
Specifici alla realizzazione del progetto, in questo caso sarebbero le ore di lavoro.

Supponiamo per semplicita' che 
1. i 3 membri del team siano pagati 20 Eur/ora.
2. che ogni membro lavori 2 ore/gg per questo progetto
3. la durata del progetto sia di 65 gg

Costo Diretto = 20euro x 2ore x 65gg x 3membri = 7.800,00 Euri

### Costi indiretti
Supponiamo 
1. costo PC = 1.000 Euri
2. durata PC = 4 anni = 48 mesi
3. Durata progetto 3 mesi

Costo PC = 3pc x 1.000Euri x 3mesi / 48mesi =~ 190 Euri
Altri costi = 110 Euri

Costi Indiretti = 190 + 110 = 300 Euri

### Costo totale progetto
7.800 + 300 = 8.100 Euri

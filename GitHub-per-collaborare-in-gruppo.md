<article itemscope="" itemtype="http://schema.org/Article" itemprop="mainEntity">

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">In questo post vedremo come possiamo migliorare le conoscenze su </font></font><a href="https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">VCS (Version Control System)</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> e rendere il nostro processo di sviluppo più strutturato per lavorare con una comunità o colleghi per una migliore programmazione collaborativa.</font></font></p>

<h2>
  <a name="catalog" href="#catalog" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Indice:
</font></font></h2>

<ul>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">organizzazioni</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fork</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Richieste pull</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Processo di revisione del codice</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Distribuzione</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">tag</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Uscite</font></font></li>
<li><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Funzionalità avanzate</font></font></li>
</ul>

<p>Per poter collaborare con PARI POTERI allo stesso progetto, abbiamo bisogno di un progetto che non sia di qualcuno in particolare, ma di un gruppo di persone che in GitHub e' chiamato ORGANIZATION</p>

<h3>
  <a name="organizations" href="#organizations" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  organizzazioni
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">L'organizzazione è come creare un gruppo in GitHub proprio come i gruppi in altri social media o piattaforme di messaggistica come Facebook, WhatsApp, Skype, ecc.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--X322DpS7--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/cdkqkboprlm29adqcs4w.jpg" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--X322DpS7--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/cdkqkboprlm29adqcs4w.jpg" alt="Foto di persone al pugno di lavoro urtando" loading="lazy"></a></p>

<p>

</p>
Nell'organizzazione ci saranno Amministratori che potranno gestire il gruppo, come aggiungere e eliminare membri, e membri ordinari che possono contribuire al progetto ma non gestirlo.
<p>

<font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Cominciamo creando un'organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vai alla homepage di </font></font><a href="https://github.com/"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">GitHub</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> o </font></font><a href="https://github.com/"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">fai clic qui</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> per vedere la seguente schermata.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--QZCvg08O--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/qn81ijxls98grv0eenov.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--QZCvg08O--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/qn81ijxls98grv0eenov.png" alt="GitHub schermata iniziale" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Se non sei un hacker, devi prima accedere per vedere la schermata sopra. </font><font style="vertical-align: inherit;">😬</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">In alto a destra, hai questa </font></font><code>+</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">icona, facendo clic su di essa si aprirà questa finestra a discesa.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--H07op1V5--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/8v2h0dcu3w3epkr8yzkz.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--H07op1V5--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/8v2h0dcu3w3epkr8yzkz.png" alt="Immagine della nuova opzione di organizzazione nel menu a discesa" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"></font><strong><font style="vertical-align: inherit;">Clicca su <font style="vertical-align: inherit;">Crea nuova organizzazione</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " per creare una nuova organizzazione. </font><font style="vertical-align: inherit;">😑</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Inserisci alcuni dettagli di base come il nome dell'organizzazione, l'ID e-mail, ecc. A partire da ora, puoi crearlo nel piano gratuito poiché non creeremo alcun progetto privato. </font><font style="vertical-align: inherit;">Quando crei un'organizzazione per la tua azienda o un team in cui desideri mantenere privato il tuo progetto, devi configurare le impostazioni di pagamento in questo passaggio.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non è necessario aggiungere altri membri a partire da ora, puoi farlo in qualsiasi momento nel momento successivo. </font><font style="vertical-align: inherit;">Basta inserire gli altri dettagli obbligatori e completare la creazione di una nuova organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Congratulazioni! </font><font style="vertical-align: inherit;">Ora hai la tua organizzazione. </font><font style="vertical-align: inherit;">😎</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Le organizzazioni possono avere progetti (repository) e membri. </font><font style="vertical-align: inherit;">Quindi, dobbiamo creare un progetto nell'organizzazione per consentire alle altre persone di lavorare su di esso insieme a noi come una squadra.</font></font></p>

<p>Creiamo uno!</p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nella home page della tua organizzazione, puoi vedere un pulsante chiamato " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nuovo</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> ". </font><font style="vertical-align: inherit;">Cliccandoci sopra si aprirà una finestra in cui è possibile inserire alcuni dettagli e creare un repository proprio come creare un repository con il nostro account. </font><font style="vertical-align: inherit;">L'unica differenza è che il repository è di proprietà dell'organizzazione, NON TUO! anche se è stato creato da te... </font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non ti preoccupare. </font><font style="vertical-align: inherit;">Al momento sei l'unico amministratore della tua organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ma Anche se sei amministratore, non ti sara' possibile inviare il tuo codice al repository appena creato nella tua organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Come ho detto prima, il repository è di proprietà dell'organizzazione. </font><font style="vertical-align: inherit;">Ciò significa che ogni membro che lavora ai progetti deve sapere cosa sta succedendo. </font><font style="vertical-align: inherit;">Quello che puoi fare e' di suggerire le modifiche e inviarle come proposta. </font><font style="vertical-align: inherit;">in modo che gli altri membri esaminino il codice e quando tutti lo approvano avremo l'opzione di memorizzarlo nel REPO. </font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Va bene, come lo fanno? </font><font style="vertical-align: inherit;">È qui che entra in gioco il Forking.</font></font></p>

<h3>
  <a name="forks" href="#forks" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  forchette
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Un fork non è altro che una copia del repository.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Forchiamo!</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nella homepage del progetto della tua organizzazione, puoi vedere un pulsante chiamato " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fork</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " in alto a destra, come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--V29vKp93--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lxxikwcy3ol8srommnky.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--V29vKp93--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lxxikwcy3ol8srommnky.png" alt="Immagine dell'opzione Fork" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quando esegui il fork del repository appena creato nell'organizzazione, ti verrà chiesto con quale account desideri creare questo fork. </font><font style="vertical-align: inherit;">Fai clic sul tuo account dove vedi il tuo nome utente e la tua foto del profilo. </font><font style="vertical-align: inherit;">Ora hai la copia del repository della tua organizzazione sotto il tuo account. </font><font style="vertical-align: inherit;">Si chiama il fork del repository dell'organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Sai cosa, sei il proprietario di questo repository fork copiato. </font><font style="vertical-align: inherit;">(Anche se eredita alcune delle sue proprietà del repository dell'organizzazione come le configurazioni di sicurezza, ecc.)</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Qual è la differenza tra il fork e il tuo repository?</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il fork è sempre collegato al repository originale di altri e delle altre organizzazioni come genitore. </font><font style="vertical-align: inherit;">Quindi, se vuoi proporre una modifica del codice al loro repository, puoi facilmente dare dalle forcelle poiché a quanto pare è genitore.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non è possibile proporre modifiche al codice ad altri repository da altri repository creati sul proprio account. </font><font style="vertical-align: inherit;">Semplicemente non funziona così.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Puoi creare un numero qualsiasi di filiali e modificare qualsiasi cosa in questo progetto spingendo i tuoi impegni.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ma come suggeriamo queste modifiche al repository dell'organizzazione? </font><font style="vertical-align: inherit;">Procedere ulteriormente per trovare la risposta.</font></font></p>

<h3>
  <a name="pull-requests" href="#pull-requests" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Richieste pull
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">La richiesta pull (AKA PR) è il metodo di proposta di modifiche al codice nel repository principale o anche da un ramo all'altro nello stesso repository.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ogni volta che lavori su una funzione o correggi un bug o anche qualche modifica casuale del codice, di solito commetti il ​​codice e invii al cloud sul tuo repository personale. </font><font style="vertical-align: inherit;">Nel repository dell'organizzazione, non puoi semplicemente spingere le tue modifiche così come sono. </font><font style="vertical-align: inherit;">Devi proporre la modifica e gli altri membri dell'organizzazione devono rivedere e unire la modifica proposta con il repository dell'organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi, non saresti l'unico a prendersi la colpa quando qualcosa andrà storto nella base di codice. </font><font style="vertical-align: inherit;">😝</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ma la richiesta pull non è solo una proposta di modifica. </font><font style="vertical-align: inherit;">È un forum dedicato per discutere la modifica del codice proposta. </font><font style="vertical-align: inherit;">Se ci sono problemi con le modifiche o qualcosa deve essere discusso su alcune modifiche al codice, i membri dell'organizzazione possono inviare feedback nella richiesta pull e persino modificare il codice spingendo i commit di follow-up.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vediamo questo in azione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Clonare il repository fork sul computer locale. </font><font style="vertical-align: inherit;">Crea un nuovo ramo, chiamiamolo </font></font><code>feature/first-proposal</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">e apporta alcune modifiche al codice nel ramo e invia il commit al tuo fork nel cloud.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Se non sai come farlo, fai riferimento al mio </font></font><a href="https://dev.to/ravirajthedeveloper/what-is-git-and-github-and-how-to-use-github-2mb1"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">articolo precedente</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> .</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ora apri il repository fork nel browser. </font><font style="vertical-align: inherit;">È possibile visualizzare un menu a discesa per modificare il progetto come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--FO5nxkIU--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/g079upf40l2a4uy3b9ng.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--FO5nxkIU--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/g079upf40l2a4uy3b9ng.png" alt="Immagine dell'elenco dei rami a discesa" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ora vai al tuo nuovo ramo selezionando </font></font><code>feature/first-proposal</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">nel menu a discesa.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Solleva una richiesta pull facendo clic su " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nuova richiesta pull</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " accanto al </font><strong><font style="vertical-align: inherit;">menu</font></strong><font style="vertical-align: inherit;"> a discesa di selezione del ramo. </font><font style="vertical-align: inherit;">Ora vedrà in anteprima la richiesta pull che stai per raccogliere. </font><font style="vertical-align: inherit;">Puoi modificare qualsiasi dettaglio, modificare il nome della richiesta pull e cambiare il ramo principale a cui stai proponendo la modifica del codice. </font><font style="vertical-align: inherit;">Una volta che sei sicuro di tutti i dettagli, fai clic su " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Crea richiesta pull</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " per confermare la proposta.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Hai inviato correttamente una richiesta Pull al repository dell'organizzazione. </font><font style="vertical-align: inherit;">Ora tutto ciò che dobbiamo fare è consentire a qualsiasi altro membro dell'organizzazione di rivedere questa richiesta pull condividendo il link a questo PR. </font><font style="vertical-align: inherit;">Puoi semplicemente copiarlo dalla barra degli indirizzi del browser.</font></font></p>

<h3>
  <a name="code-review-process" href="#code-review-process" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Processo di revisione del codice
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quando si genera un PR, gli altri membri dell'organizzazione riesaminano il proprio codice solo per assicurarsi di non aver interrotto alcuna funzionalità esistente del progetto aggiungendo del codice aggiuntivo o rimuovendo del codice. </font><font style="vertical-align: inherit;">😝</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ed è viceversa, dovrai rivedere il codice dei tuoi compagni di squadra in modo da sapere cosa sta succedendo con il progetto.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi come lo facciamo?</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fai clic sulla scheda che dice " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">File modificati</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito, che aprirà una pagina che mostra tutte le modifiche al codice in alcuni codici colore in tutti i file che tu o il tuo compagno di squadra avete cambiato.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--KrhIMHTC--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ao9ggrdegawxk7jzp77c.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--KrhIMHTC--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ao9ggrdegawxk7jzp77c.png" alt="L'immagine del pulsante File è stata modificata" loading="lazy"></a></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--ECRX-V6O--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/cbvs6z7ywgnxe82zmz7s.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--ECRX-V6O--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/cbvs6z7ywgnxe82zmz7s.png" alt="L'immagine delle differenze di codice cambia con il colore rosso e verde" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nell'immagine sopra, i codici mostrati in verde sono quelli che sono stati aggiunti al progetto e quelli mostrati in rosso vengono rimossi dal progetto. </font><font style="vertical-align: inherit;">Inoltre, puoi vedere </font></font><code>+</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">o </font></font><code>-</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">segni prima di ogni riga che si spiega da sé come lo stesso scopo dei codici colore.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il revisore deve passare attraverso tutte le modifiche al codice e vedere se c'è qualche errore fatto nel codice che è ovvio. </font><font style="vertical-align: inherit;">In caso di errori o se qualcosa deve essere fatto in modo diverso o perso, il revisore può lasciare un commento alla richiesta. </font><font style="vertical-align: inherit;">Non è necessario andare da nessuna parte per inserire un commento, una caratteristica straordinaria che GitHub ti ha fatto è che puoi lasciare un commento su qualsiasi riga e indicherà la riga esatta a chiunque visualizzi la PR in seguito.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Passando il mouse sopra il codice, puoi vedere un pulsante di colore blu con l' </font></font><code>+</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">icona (più) prima dell'inizio della riga, facendo clic su di essa si aprirà una casella di commento nella stessa riga. </font><font style="vertical-align: inherit;">Puoi digitare qualsiasi cosa, taggare chiunque nell'organizzazione e puoi fare molte altre cose proprio come qualsiasi altra casella di commento. </font><font style="vertical-align: inherit;">Anche gli emoji sono supportati. </font><font style="vertical-align: inherit;">😉</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi il richiedente riceverà una notifica tramite e-mail e nelle notifiche GitHub sul commento nel proprio PR. </font><font style="vertical-align: inherit;">E anche il revisore può informare il richiedente in qualsiasi chat per ottenere la sua attenzione immediata. </font><font style="vertical-align: inherit;">Le conversazioni nel PR possono essere continuate oppure è possibile apportare e apportare modifiche pertinenti con ulteriori commit allo stesso ramo.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Dopo che il richiedente si rivolge a tutti i commenti lasciati dal revisore, ora la pagina " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">File modificati</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " verrà aggiornata e il revisore dovrà ripetere le modifiche per assicurarsi che non ci siano cose peggiori nei prossimi commit. </font><font style="vertical-align: inherit;">😝</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Si prega di leggere </font></font><a href="https://hackernoon.com/the-art-of-humanizing-pull-requests-prs-b520588eb345"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">questo articolo</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> , è un articolo interessante su come la richiesta pull e il processo di revisione del codice devono essere eseguiti in modo educato e amichevole.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Una volta che tutto sembra a posto, il revisore deve approvare la richiesta pull facendo clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Rivedi modifiche</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " e inviare con il </font><font style="vertical-align: inherit;">pulsante di opzione </font><font style="vertical-align: inherit;">" </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Approva</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " selezionato come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--6TuCpCia--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ax0dplfn7psx9kzuvgo5.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--6TuCpCia--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ax0dplfn7psx9kzuvgo5.png" alt="Immagine dell'opzione di approvazione della richiesta pull" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">E unisci la richiesta pull con il ramo principale del repository dell'organizzazione facendo clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Unisci richiesta pull</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " e confermandolo come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--Gw2PSNFJ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/f9q2n7n5pcv4vbqzszoc.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--Gw2PSNFJ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/f9q2n7n5pcv4vbqzszoc.png" alt="Immagine del pulsante di richiesta pull pull" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">La richiesta pull non deve essere approvata per essere unita al repository dell'organizzazione a meno che non sia configurata in questo modo. </font><font style="vertical-align: inherit;">Quindi, puoi rivedere tu stesso le modifiche al codice e unirle con il ramo principale senza approvazione. </font><font style="vertical-align: inherit;">Ma idealmente, non è consigliato.</font></font></p>

<h3>
  <a name="deployment" href="#deployment" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Distribuzione
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nei progetti dell'organizzazione, implementeremo il codice da qualche parte tramite FTP o alcuni strumenti di containerizzazione (Docker o Kubernetes) sul cloud attraverso qualsiasi fornitore di servizi come Amazon Web Services, Azure Cloud, Google Cloud Platform per citarne alcuni.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ogni volta che apportiamo modifiche, potremmo voler distribuire il codice in qualsiasi istanza del server creata in uno dei servizi cloud.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Va benissimo se l'hai già fatto o ne hai mai sentito parlare. </font><font style="vertical-align: inherit;">Non lo faremo ora perché è un argomento ampio da imparare in modo dedicato.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Se il team DevOps o altre persone fanno questo lavoro nella tua organizzazione, è il momento giusto per impararlo e lavorare con loro su questo processo in quanto sta diventando sempre più un set di competenze richiesto anche per gli sviluppatori.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non tratteremo le fasi di implementazione in quanto ci sono tonnellate di risorse disponibili per ciascun fornitore di servizi sui loro siti Web ufficiali e altre risorse online. </font><font style="vertical-align: inherit;">Vedremo solo come archiviamo la diversa versione della base di codice con l'uso di git e come differenzeremo l'ultima versione rilasciata per semplificare il processo di distribuzione.</font></font></p>

<h3>
  <a name="tags" href="#tags" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  tag
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">I tag non sono altro che denominare una versione rilasciata del progetto e mantengono tutti i file del progetto in qualsiasi fase in un formato compresso come backup.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il processo è simile ai rami.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Creiamo un tag eseguendo il comando seguente aprendo una finestra terminale nella directory del progetto. </font></font><br>
<code>git tag v1.0</code><br>
<em><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">v1.0</font></font></em><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> è il nome del tag qui. </font><font style="vertical-align: inherit;">È proprio come un nome di ramo, puoi digitare qualsiasi cosa invece di quello.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Spingiamo questo tag nel repository fork nel cloud. </font></font><br>
<code>git push origin v1.0</code><br><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
Il comando sopra spingerà il tag sul tuo fork, il che significa che hai preso i file di progetto di backup nel tuo cloud. </font><font style="vertical-align: inherit;">Può essere recuperato e ripristinato in qualsiasi momento. </font><font style="vertical-align: inherit;">Quando qualcosa collassa nel server distribuito, è possibile utilizzare questi tag per ripristinare la versione precedente del progetto. </font><font style="vertical-align: inherit;">Di solito, i tag vengono inseriti nel repository dell'organizzazione anziché nel repository fork di chiunque per mantenere i tag disponibili a livello di organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi, come possiamo ripristinare un tag trasferito nel cloud?</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il comando </font></font><code>git fetch origin</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">recupererà tutti i rami come sai. </font><font style="vertical-align: inherit;">Inoltre scaricherà tutti i tag sul tuo computer locale.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Potete vedere tutti i tag eseguendo, </font></font><code>git tag</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">. </font><font style="vertical-align: inherit;">Elencherà i nomi di tutti i tag nel tuo computer locale.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Diciamo che hai fatto molti commit e sei passato con qualche altra filiale e il proprietario / gestore del prodotto ti chiede di eseguire il rollback alla </font><font style="vertical-align: inherit;">versione </font></font><em><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">v1.0</font></font></em><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> nell'ambiente di sviluppo nel server cloud.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Puoi recuperare tutti i tag dal cloud usando i comandi sopra elencati. </font><font style="vertical-align: inherit;">È possibile ripristinare un tag particolare utilizzando </font></font><code>git checkout origin/v1.0</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">proprio come il checkout a un ramo. </font><font style="vertical-align: inherit;">Ripristinerà il codice dal tag v1.0 durante il backup. </font><font style="vertical-align: inherit;">Ora puoi procedere con la distribuzione del codice sul server dal tuo computer locale.</font></font></p>

<h3>
  <a name="releases" href="#releases" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Uscite
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Distribuzioni multiple lungo la linea, tu o i tuoi membri del team non sarete in grado di ricordare quale versione viene distribuita quando e perché. </font><font style="vertical-align: inherit;">Inoltre, non possiamo avere una traccia di quale versione sia attualmente disponibile nel server. </font><font style="vertical-align: inherit;">Quindi abbiamo bisogno di seguirlo manualmente da qualche parte o semplicemente facciamo quanto segue per tenere traccia della versione live rilasciata del progetto.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Puoi trovare una scheda chiamata " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">release</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--lHgpgPHz--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/dth59za3j6y2t0r9ydsv.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--lHgpgPHz--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/dth59za3j6y2t0r9ydsv.png" alt="Immagine della scheda Rilasci" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fare clic sulla </font><font style="vertical-align: inherit;">scheda </font><font style="vertical-align: inherit;">" </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Tag</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito per visualizzare l'elenco dei tag finora trasferiti nel repository cloud.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--LbMYbf_6--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/26zpy59j6gh88cbp6vzk.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--LbMYbf_6--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/26zpy59j6gh88cbp6vzk.png" alt="Immagine della scheda Tag" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Seleziona il tag che desideri nominare come ultima versione. </font><font style="vertical-align: inherit;">Quindi fare clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Modifica tag</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " nell'angolo in alto a destra, come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--7y4O0bX3--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/9rni3yaqqgsjb5v7d91q.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--7y4O0bX3--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/9rni3yaqqgsjb5v7d91q.png" alt="Immagine dell'opzione per modificare il tag" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ora ti chiederanno alcuni dettagli da compilare. Non preoccuparti, non è una domanda di lavoro, ha solo pochi campi da digitare. 😉</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Digita qualsiasi nome nel campo " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Titolo rilascio</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> ", lo stesso del nome del tag andrebbe bene. </font><font style="vertical-align: inherit;">Quindi digita qualsiasi riepilogo su questa versione per informare i tuoi compagni di squadra sulla versione, se lo desideri, altrimenti lasciala vuota.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vai avanti e invia il rilascio.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ora puoi vedere i dettagli di questo tag in alto contrassegnati come " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ultima versione</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " nella </font><font style="vertical-align: inherit;">pagina </font><font style="vertical-align: inherit;">" </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Rilasci</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--hGm-IK1d--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lvynknm81z45pxpr9pzb.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--hGm-IK1d--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lvynknm81z45pxpr9pzb.png" alt="Immagine dei dettagli dell'ultima versione" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Puoi seguire gli stessi passaggi per inviare un nuovo tag ogni volta che è necessario distribuire una nuova versione sul server cloud.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Eccezionale! </font><font style="vertical-align: inherit;">Oggi abbiamo terminato i flussi di lavoro di base seguiti nella programmazione collaborativa nelle organizzazioni.</font></font></p>

<h3>
  <a name="advanced-features" href="#advanced-features" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Funzionalità avanzate
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Di seguito sono riportate alcune delle funzionalità avanzate di Git che è possibile utilizzare per rendere più intelligente il processo di sviluppo.</font></font></p>

<ul>
<li><p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Salvare le modifiche al codice in memoria senza eseguirne il commit o la perdita con la funzione di </font></font><code>git stash</code></p></li>
<li><p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Modifica i messaggi di commit, schiacciando più commit in uno, rimuovi un commit in un ramo e molto altro con la funzione "Rebase" usando il comando </font></font><code>git rebase</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">.</font></font></p></li>
<li><p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vedi tutti i registri delle commit e anche il codice cambia con il </font></font><code>git log</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">comando.</font></font></p></li>
<li><p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Utilizzare qualsiasi commit particolare effettuato in passato nel ramo corrente con l'uso del </font></font><code>git cherry-pick</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">comando</font></font></p></li>
<li><p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Guarda le modifiche al codice con opzioni di filtro intelligenti come l'autore del commit o una determinata parola nel codice e molto altro per trovare eventuali commit in passato con il </font></font><code>git blame</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">comando</font></font></p></li>
</ul>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Tutti i suddetti comandi devono essere utilizzati con alcune altre opzioni passate insieme per farlo funzionare effettivamente. </font><font style="vertical-align: inherit;">Scoprili prima di usarli e assicurati di non comprimere la base di codice e perdere nulla.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Se ti piace questo post, ti piace. </font><font style="vertical-align: inherit;">Aggiungilo anche ai preferiti se lo hai trovato davvero utile. </font><font style="vertical-align: inherit;">😉</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Connettiamoci su piattaforme social,</font></font></p>

<p><a href="https://github.com/ravirajthedeveloper"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">GitHub</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> , </font></font><a href="https://www.linkedin.com/in/ravirajsubramanian"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">LinkedIn</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> , </font></font><a href="https://twitter.com/ThisIsRaviraj"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Twitter</font></font></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Buona codifica. </font><font style="vertical-align: inherit;">👩💻🙂</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">- </font></font><a href="https://about.me/ravirajsubramanian"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Raviraj Subramanian</font></font></a></p>


      </div>
      <div class="article-actions" id="article-reaction-actions">
  <button id="reaction-butt-like" class="article-reaction-butt like-reaction-button activated" data-category="like" alt="heart-emoji" title="cuore">
    <img alt="cuore" src="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/emoji/emoji-one-heart-855b5a6263042e4c9448cf2cb0dd2e201598b77b1e3f1dc041492bc0128d9fb8.png"><span class="reaction-number" id="reaction-number-like"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">29</font></font></span>
  </button>
  <button id="reaction-butt-unicorn" class="article-reaction-butt unicorn-reaction-button activated" data-category="unicorn" alt="unicorn-emoji" title="unicorno">
    <img alt="unicorno" src="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/emoji/emoji-one-unicorn-695106da1194513bfa0092f1a75943f59089be7d6addbc7459bdfab80f5709e6.png"><span class="reaction-number" id="reaction-number-unicorn"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">13</font></font></span>
  </button>
  <button id="reaction-butt-readinglist" class="article-reaction-butt readinglist-reaction-button activated" data-category="readinglist" alt="unicorn-emoji" title="lista di lettura">
    <img alt="lista di lettura" src="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/emoji/emoji-one-bookmark-040f92162fa88c379d9d4e04bc5c192b1eb0b080d109dfaf3c9b1a60a1aeef0a.png"><span class="reaction-number" id="reaction-number-readinglist"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">26</font></font></span>
  </button>
  <a class="article-actions-tweet-button" id="article-actions-tweet-button" rel="noopener" target="_blank" href="https://twitter.com/intent/tweet?text=&quot;How%20to%20use%20Git%20and%20GitHub%20for%20collaborative%20programming%3F&quot; by Raviraj Subramanian %23DEVcommunity https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3">
    <img src="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/twitter-99c56e7c338b4d5c17d78f658882ddf18b0bbde5b3f42f84e7964689e7e8fb15.svg" alt="logo twitter">
  </a>
  <a class="article-actions-comments-count" href="#comments" id="jump-to-comments"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
    DISCUSS
       </font></font><span class="article-actions-comments-count-number"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">(3)</font></font></span>
  </a>
  <div class="article-share-action-block">
    <button id="article-show-more-button" class="dropbtn" aria-label="Attiva / disattiva il menu a discesa">
      <img src="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/three-dots-943ace87a6e3393984e260d09db4d12e3793f6658c33197e93c01ba552c165ba.svg" class="dropdown-icon" alt="icona del menu a discesa">
    </button>
    <div class="dropdown-content">
      <div>
        <div class="dropdown-link-row">
          <clipboard-copy for="article-copy-link-input" aria-live="polite" aria-controls="article-copy-link-announcer" tabindex="0" role="button">
            <input type="text" id="article-copy-link-input" value="https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3" readonly="">
            <img id="article-copy-icon" src="https://practicaldev-herokuapp-com.freetls.fastly.net/assets/content-copy-d564d822fccd292272dc5db1b788fe414691a408b10ccf1b34dfc366bd19eeeb.svg" alt="Copy to Clipboard">
            <span id="article-copy-link-announcer" role="alert" hidden="">Copied to Clipboard</span>
          </clipboard-copy>
        </div>
        <web-share-wrapper shareurl="https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3" sharetext="How to use Git and GitHub for collaborative programming?" template="web-share-button">
          <div class="dropdown-link-row">
            <a target="_blank" href="https://twitter.com/intent/tweet?text=&quot;How%20to%20use%20Git%20and%20GitHub%20for%20collaborative%20programming%3F&quot; by Raviraj Subramanian %23DEVcommunity https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3">
              Share to Twitter
            </a>
          </div>
          <div class="dropdown-link-row">
            <a target="_blank" href="https://www.linkedin.com/shareArticle?mini=true&amp;url=https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3&amp;title=How to use Git and GitHub for collaborative programming?&amp;summary=Usage of Git and GitHub features for a better development process as an organization&amp;source=dev.to">
              Share to LinkedIn
            </a>
          </div>
          <div class="dropdown-link-row">
            <a target="_blank" href="https://www.reddit.com/submit?url=https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3&amp;title=How to use Git and GitHub for collaborative programming?">
              Share to Reddit
            </a>
          </div>
          <div class="dropdown-link-row">
            <a target="_blank" href="https://news.ycombinator.com/submitlink?u=https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3&amp;t=How to use Git and GitHub for collaborative programming?">
              Share to Hacker News
            </a>
          </div>
          <div class="dropdown-link-row">
            <a target="_blank" href="https://www.facebook.com/sharer.php?u=https://dev.to/ravirajthedeveloper/how-to-use-git-and-github-for-collaborative-programming-14a3">
              Share to Facebook
            </a>
          </div>
        </web-share-wrapper>
        <template id="web-share-button">
          <div class="dropdown-link-row"><a href="#">Share Post</a></div>
        </template>
        <div class="dropdown-link-row"><a href="/report-abuse">Report Abuse</a></div>
      </div>
    </div>
  </div>
</div>
      <div class="html-variant-wrapper" id="html-variant-article-show-below-article" data-variant-id="157">
        <style>
.base-article-show-sidebar-variant {
  font-size: 1.1em;
  line-height: 1.4em;
  margin: 15px auto 5px;
  width: 290px;
  padding: 0px 0px 10px;
  background: #021838;
  color: white;
  border-radius: 3px;
}

.base-article-show-sidebar-variant a {
  color: #a3c9ff;
  text-decoration: underline;
}


.base-article-show-sidebar-variant img {
  width: 100%;
  border-top-left-radius: 3px;
  border-top-right-radius: 3px;
}


.base-article-show-sidebar-variant p {
  padding: 0px 20px;
}
</style>


<div class="base-article-show-sidebar-variant">
  <img src="https://i.giphy.com/media/tHpaQSfGp0C1rwhxAa/giphy.gif">
  <p>
   <b><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Occhi dolenti?</font></font></b>
  </p>
  <p>
   <b><a href="/enter"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">dev.to</font></font></a></b><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> ora ha la modalità dark.
  </font></font></p>
  <p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
    Vai alla sezione "misc" delle </font></font><b><a href="/enter"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">tue impostazioni</font></font></a></b><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> e seleziona il </font></font><b><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">tema notte</font></font></b><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> ❤️
  </font></font></p>
</div>
      </div>

    </article>
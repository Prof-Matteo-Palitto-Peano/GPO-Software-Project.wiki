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

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Devi prima accedere al tuo account di GitHub per poter vedere la schermata sopra. </font><font style="vertical-align: inherit;">😬</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">In alto a destra, hai questa </font></font><code>+</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">icona, facendo clic su di essa si aprirà questa finestra a discesa.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--H07op1V5--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/8v2h0dcu3w3epkr8yzkz.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--H07op1V5--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/8v2h0dcu3w3epkr8yzkz.png" alt="Immagine della nuova opzione di organizzazione nel menu a tendina" loading="lazy"></a></p>

<p>Clicca su "<font style="vertical-align: inherit;"></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Crea nuova organizzazione</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " per creare una nuova organizzazione. </font><font style="vertical-align: inherit;">😑</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Inserisci alcuni dettagli di base come il nome dell'organizzazione, l'ID e-mail, ecc. A partire da ora, puoi crearlo nel piano gratuito poiché non creeremo alcun progetto privato. </font><font style="vertical-align: inherit;">Quando crei un'organizzazione per la tua azienda o un team in cui desideri mantenere privato il tuo progetto, devi configurare le impostazioni di pagamento in questo passaggio.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non è necessario aggiungere altri membri a partire da ora, puoi farlo in qualsiasi momento nel momento successivo. </font><font style="vertical-align: inherit;">Basta inserire gli altri dettagli obbligatori e completare la creazione di una nuova organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Congratulazioni! </font><font style="vertical-align: inherit;">Ora hai la tua organizzazione. </font><font style="vertical-align: inherit;">😎</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Le organizzazioni possono avere progetti (repository) e membri. </font><font style="vertical-align: inherit;">Quindi, dobbiamo creare un progetto nell'organizzazione per consentire alle altre persone di lavorare su di esso insieme a noi come una squadra.</font></font></p>

<p>Creiamo uno!</p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nella home page della tua organizzazione, puoi vedere un pulsante chiamato " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nuovo</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> ". </font><font style="vertical-align: inherit;">Cliccandoci sopra si aprirà una finestra in cui è possibile inserire alcuni dettagli e creare un repository proprio come creare un repository con il nostro account. </font><font style="vertical-align: inherit;">L'unica differenza è che il repository è di proprietà dell'organizzazione, NON TUO! anche se è stato creato da te... </font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non ti preoccupare. </font><font style="vertical-align: inherit;">Al momento sei l'unico amministratore della tua organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ma anche se sei amministratore, non ti sara' possibile inviare il tuo codice al repository appena creato nella tua organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Come ho detto prima, il repository è di proprietà dell'organizzazione. </font><font style="vertical-align: inherit;">Ciò significa che ogni membro che lavora ai progetti deve sapere cosa sta succedendo. </font><font style="vertical-align: inherit;">Quello che puoi fare e' di suggerire le modifiche e inviarle come proposta. </font><font style="vertical-align: inherit;">in modo che gli altri membri esaminino il codice e quando tutti lo approvano avremo l'opzione di memorizzarlo nel REPO. </font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Come si fa a proporre una modifica del codice? </font><font style="vertical-align: inherit;">È qui che entra in gioco il Forking.</font></font></p>

<h3>
  <a name="forks" href="#forks" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Fork
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Un fork non è altro che una copia di un repository non tuo.</font></font></p>
<p>Mentre il REPO originale non e' tuo e non lo puoi modificare, la copia e' tua e puoi apportare tutte le modifiche che ritieni giuste</p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nella homepage del progetto della tua organizzazione, puoi vedere un pulsante chiamato " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fork</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " in alto a destra, come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--V29vKp93--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lxxikwcy3ol8srommnky.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--V29vKp93--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lxxikwcy3ol8srommnky.png" alt="Immagine dell'opzione Fork" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quando esegui il fork del repository appena creato nell'organizzazione, ti verrà chiesto con quale account desideri creare questo fork. </font><font style="vertical-align: inherit;">Fai clic sul tuo account dove vedi il tuo nome utente e la tua foto del profilo. </font><font style="vertical-align: inherit;">Ora hai la copia del repository della tua organizzazione sotto il tuo account. </font><font style="vertical-align: inherit;">Si chiama il fork del repository dell'organizzazione.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Qual è la differenza tra un REPO ottenuto con il FORK e un tuo repository personale creato ex-novo?</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il fork è sempre collegato al repository originale che sia di altri o di organizzazioni. </font><font style="vertical-align: inherit;">Quindi, una volta apportate delle modifiche, se vuoi, puoi proporle al repository genitore da cui hai fatto il fork.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non è invece possibile proporre modifiche al codice ad altri repository dai repository creati ex-novo sul proprio account. </font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ma come possiamo suggerire queste modifiche al repository dell'organizzazione? </font></font></p>

<h3>
  <a name="pull-requests" href="#pull-requests" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Richieste PULL
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">La richiesta pull (PR dall'ingelse Pull Request) è il metodo di proposta di modifiche al codice nel repository principale o anche da un ramo all'altro nello stesso repository.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ogni volta che lavori su una funzione o correggi un bug o anche qualche modifica casuale del codice, di solito fai un COMMIT del nuovo ​​codice e lo invii al CLOUD(GitHub) sul tuo repository personale (operazione di PUSH). </font><font style="vertical-align: inherit;">Nel repository dell'organizzazione, non puoi semplicemente spingere le tue modifiche così come sono. </font><font style="vertical-align: inherit;">Devi proporre la modifica agli altri membri dell'organizzazione, i quali devono poter analizzare e approvare la modifica proposta.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi, non saresti l'unico a prendersi la colpa quando qualcosa andrà storto nel codice. </font><font style="vertical-align: inherit;">😝</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ma la richiesta pull non è solo una proposta di modifica. </font><font style="vertical-align: inherit;">È un forum dedicato per discutere la modifica del codice proposto. </font><font style="vertical-align: inherit;">Se ci fossero problemi con le modifiche o qualcosa deve essere discusso su alcune modifiche al codice, i membri dell'organizzazione possono inviare feedback nella richiesta pull e persino modificare il codice spingendo i commit di follow-up.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vediamo come fare.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Clonare il repository fork sul computer locale. </font><font style="vertical-align: inherit;">Crea un nuovo ramo, chiamiamolo </font></font><code>NuovaFunzione</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">e apporta alcune modifiche al codice nel ramo e invia il commit al tuo fork nel cloud.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Se non sai come farlo, fai riferimento al seguente </font></font><a href="https://dev.to/ravirajthedeveloper/what-is-git-and-github-and-how-to-use-github-2mb1"><font style="vertical-align: inherit;">articolo</font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ora apri il repository che hai FORKato nel browser. </font><font style="vertical-align: inherit;">È possibile selezionare il RAMO su cui stai lavorando mediante il menu a tendina.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--FO5nxkIU--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/g079upf40l2a4uy3b9ng.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--FO5nxkIU--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/g079upf40l2a4uy3b9ng.png" alt="elenco dei rami" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Seleziona il tuo nuovo ramo </font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Avvia una richiesta PULL facendo clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nuova richiesta pull</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " che trovi accanto al </font><strong><font style="vertical-align: inherit;">menu</font></strong><font style="vertical-align: inherit;"> a discesa di selezione del ramo. </font><font style="vertical-align: inherit;">Vedrai in anteprima la richiesta PULL che stai per innoltrare. </font><font style="vertical-align: inherit;">Puoi modificare qualsiasi dettaglio, modificare il nome della richiesta PULL e cambiare il ramo principale a cui stai proponendo la modifica del codice. </font><font style="vertical-align: inherit;">Una volta che sei sicuro di tutti i dettagli, fai clic su " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Crea richiesta pull</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " per confermare la proposta.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">In questo modo hai inviato una richiesta Pull al repository dell'organizzazione. </font><font style="vertical-align: inherit;">Ora tutto ciò che bisogna fare è consentire a qualsiasi altro membro dell'organizzazione di visionare questa richiesta PULL condividendo il link di questo PR. </font><font style="vertical-align: inherit;">Puoi semplicemente copiarlo dalla barra degli indirizzi del browser per condividerlo.</font></font></p>

<h3>
  <a name="code-review-process" href="#code-review-process" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Processo di revisione del codice
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quando si genera un PR, gli altri membri dell'organizzazione riesaminano le tue modifiche per assicurarsi che tu non abbia rimosso nessuna funzionalità esistente del progetto aggiungendo del codice aggiuntivo o rimuovendo del codice. </font><font style="vertical-align: inherit;">😝</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Viceversa, dovrai esaminare le modifiche al codice dei tuoi compagni di squadra in modo da sapere cosa sta succedendo con il progetto.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vediamo come avviene la revisione del codice:</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fai clic sulla scheda che dice " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">File modificati</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito, che aprirà una pagina che mostra tutte le modifiche al codice.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--KrhIMHTC--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ao9ggrdegawxk7jzp77c.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--KrhIMHTC--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ao9ggrdegawxk7jzp77c.png" alt="L'immagine del pulsante File è stata modificata" loading="lazy"></a></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--ECRX-V6O--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/cbvs6z7ywgnxe82zmz7s.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--ECRX-V6O--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/cbvs6z7ywgnxe82zmz7s.png" alt="L'immagine delle differenze di codice cambia con il colore rosso e verde" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nell'immagine sopra, i codici mostrati in verde sono quelli che sono stati aggiunti al progetto e quelli mostrati in rosso vengono rimossi dal progetto. </font><font style="vertical-align: inherit;">Inoltre, puoi vedere i simpboli</font></font><code>+</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">o </font></font><code>-</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> all'inizio di ogni riga.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il revisore deve esaminare  tutte le modifiche al codice e verificare che non presenti qualche errore che sia ovvio. </font><font style="vertical-align: inherit;">In caso di errori o se qualcosa deve essere fatto in modo diverso, il revisore può lasciare un commento alla richiesta. </font><font style="vertical-align: inherit;">GitHub ti da la possibilita' di lasciare un commento su qualsiasi riga del codice e indicherà la riga esatta a chiunque visualizzi la PR in seguito.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Passando il mouse sopra il codice, puoi vedere un pulsante di colore blu con l' </font></font><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">icona (<code>+</code>) prima dell'inizio della riga, facendo clic su di essa si aprirà una casella di commento nella stessa riga. </font><font style="vertical-align: inherit;">Puoi digitare qualsiasi cosa, taggare chiunque nell'organizzazione e puoi fare molte altre cose proprio come qualsiasi altra casella di commento. </font><font style="vertical-align: inherit;">Anche gli emoji sono supportati. </font><font style="vertical-align: inherit;">😉</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi il richiedente della PR riceverà una notifica tramite e-mail e nelle notifiche GitHub. </font><font style="vertical-align: inherit;">Il revisore, se volesse, può informare l'autore della proposta sulla chat/forum del PR per richiamare la sua attenzione immediata. </font><font style="vertical-align: inherit;">Le conversazioni sul PR danno la possibilita' di chiarimenti, e se opprtuno, di apportare modifiche pertinenti con ulteriori COMMIT allo stesso ramo.</font></font></p>

<p>Nel caso nuove modifiche siano state apportate, come conseguenza della discussione, il processo di revisione dovra' essere ripetuto</p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Si prega di leggere </font></font><a href="https://hackernoon.com/the-art-of-humanizing-pull-requests-prs-b520588eb345"><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">questo articolo</font></font></a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">, su come la richiesta PULL e il processo di revisione del codice debbano essere eseguiti in modo educato e amichevole.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Una volta che tutto sembra a posto, il revisore deve approvare la richiesta PULL facendo clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Rivedi modifiche</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " e inviare avendo prima selezionato l'opzione </font><font style="vertical-align: inherit;">" </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Approva</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--6TuCpCia--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ax0dplfn7psx9kzuvgo5.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--6TuCpCia--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/ax0dplfn7psx9kzuvgo5.png" alt="Immagine dell'opzione di approvazione della richiesta pull" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Una volta tutti i revisori danno la loro approvazione, l'autore della proposta avra' la possibilita' di memorizzare le modifiche sul progetto della organizzazione facendo clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Invia Modifiche (Merge PULL Request)</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--Gw2PSNFJ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/f9q2n7n5pcv4vbqzszoc.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--Gw2PSNFJ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/f9q2n7n5pcv4vbqzszoc.png" alt="Immagine del pulsante di richiesta pull pull" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">In realta' la richiesta di PULL non deve essere approvata da tutti gli altri revisori per essere inviata al repository dell'organizzazione, a meno che non sia stata configurata in questo modo. </font><font style="vertical-align: inherit;">Quindi, potresti rivedere le modifiche tu stesso e memorizzarle con il ramo principale senza approvazione. </font><font style="vertical-align: inherit;">Ma questo è altamente sconsigliato.</font></font></p>

<h3>
  <a name="deployment" href="#deployment" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Distribuzione
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nei progetti dell'organizzazione, ogni volta che apportiamo modifiche, potremmo voler distribuire il nuovo codice.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Non verra' trattta la fase di distribuzione in quanto ci sono tonnellate di risorse disponibili per ciascun fornitore di servizi sui loro siti Web ufficiali e altre risorse online. </font><font style="vertical-align: inherit;">Vedremo solo come archiviare la vecchia versione del codice con l'uso di GIT (da non confodersi con GitHub) e come differenziare l'ultima versione rilasciata per semplificare il processo di distribuzione.</font></font></p>

<h3>
  <a name="tags" href="#tags" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  tag (etichetta)
</font></font></h3>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">I tag non sono altro che un modo per distinguere una versione rilasciata dalle versioni precedenti e mantenere tutti i file delle versioni precedenti in un formato compresso come backup.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">In un certo senso un TAG è simile ai rami usati durante la fase di sviluppo...</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Nel nostro computer locale di lavoro, creiamo un tag eseguendo il comando seguente aprendo una finestra terminale nella directory del progetto. </font></font><br>
<code>git tag v1.0</code><br>
<em><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">v1.0</font></font></em><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> è il nome del tag qui. </font><font style="vertical-align: inherit;">È proprio come un nome di ramo, puoi digitare qualsiasi cosa.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Spingiamo(PUSH) questo tag nel repository fork nel cloud. </font></font><br>
<code>git push origin v1.0</code><br><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
Il comando sopra spingerà/inviera' il tag sul tuo REPO ottenuto con il FORK del REPO dell'organizzazione, il che significa che hai inviato il file di backup nel tuo account GitHub. </font><font style="vertical-align: inherit;">Il backup può essere recuperato e ripristinato in qualsiasi momento. </font><font style="vertical-align: inherit;">Quando qualcosa andasse storto nel server che ospita l'appicazione, è possibile utilizzare questi tag per ripristinare la versione precedente del progetto. </font><font style="vertical-align: inherit;">Di solito, i tag vengono inseriti nel repository dell'organizzazione anziché nel repository personale.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Quindi, come possiamo ripristinare un tag trasferito nel CLOUD?</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Il comando </font></font><code>git fetch origin</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">recupererà tutti i rami come sai. </font><font style="vertical-align: inherit;">Inoltre scaricherà tutti i tag sul tuo computer locale.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Potete vedere tutti i tag eseguendo il comando, </font></font><code>git tag</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">. </font><font style="vertical-align: inherit;">Elencherà i nomi di tutti i tag nel tuo computer locale.</font></font></p>

<p><font style="vertical-align: inherit;">È possibile ripristinare un tag particolare utilizzando </font><code>git checkout origin/v1.0</code><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">proprio come il checkout a un ramo. </font><font style="vertical-align: inherit;">Ripristinerà il codice dal tag v1.0 disponibile nel backup. </font><font style="vertical-align: inherit;">Ora puoi procedere con la distribuzione del codice sul server dal tuo computer locale.</font></font></p>

<h3>
  <a name="releases" href="#releases" class="anchor">
  </a><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">
  Distribuzioni (Releases)
</font></font></h3>

<p>E' importante tenere traccia delle varie versioni che vengono distribuite, e quindi sapere quale versione e' stata distribuita per ultima</p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Puoi trovare una scheda chiamata " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">release</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--lHgpgPHz--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/dth59za3j6y2t0r9ydsv.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--lHgpgPHz--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/dth59za3j6y2t0r9ydsv.png" alt="Immagine della scheda Rilasci" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Fare clic sulla </font><font style="vertical-align: inherit;">scheda </font><font style="vertical-align: inherit;">" </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Tag</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito per visualizzare l'elenco dei tag finora trasferiti nel repository CLOUD.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--LbMYbf_6--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/26zpy59j6gh88cbp6vzk.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--LbMYbf_6--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/26zpy59j6gh88cbp6vzk.png" alt="Immagine della scheda Tag" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Seleziona il tag che desideri nominare come ultima versione da distribuire. </font><font style="vertical-align: inherit;">Quindi fai clic sul pulsante " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Modifica tag</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " nell'angolo in alto a destra, come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--7y4O0bX3--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/9rni3yaqqgsjb5v7d91q.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--7y4O0bX3--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/9rni3yaqqgsjb5v7d91q.png" alt="Immagine dell'opzione per modificare il tag" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Compila i vari dettagli richiesti.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Digita qualsiasi nome nel campo " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Titolo rilascio</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> ", il nome del tag andrebbe bene. </font><font style="vertical-align: inherit;">Quindi digita qualsiasi riepilogo su questa versione, se lo desideri, altrimenti lasciala vuota.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Vai avanti per registrare la versione per il rilascio.</font></font></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ora puoi vedere i dettagli di questo tag in alto contrassegnato come " </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Ultima versione</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " nella </font><font style="vertical-align: inherit;">pagina </font><font style="vertical-align: inherit;">" </font></font><strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Rilasci</font></font></strong><font style="vertical-align: inherit;"><font style="vertical-align: inherit;"> " come mostrato di seguito.</font></font></p>

<p><a href="https://res.cloudinary.com/practicaldev/image/fetch/s--hGm-IK1d--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lvynknm81z45pxpr9pzb.png" class="article-body-image-wrapper"><img src="https://res.cloudinary.com/practicaldev/image/fetch/s--hGm-IK1d--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/lvynknm81z45pxpr9pzb.png" alt="Immagine dei dettagli dell'ultima versione" loading="lazy"></a></p>

<p><font style="vertical-align: inherit;"><font style="vertical-align: inherit;">Puoi seguire gli stessi passaggi per inviare un nuovo tag ogni volta che è necessario distribuire una nuova versione sul server cloud.</font></font></p>


    </article>
# Crea EduStory — skill per Gemini

**Crea albi illustrati da leggere ad alta voce: tu approvi testo e bibbia visiva, Gemini o Canva disegnano le tavole, EduStory le fa sfogliare, ascoltare e stampare.**

Nome della skill: `crea-edustory`
Versione 1.6 · 7 dicembre 2026 · da collaudare

## Cosa fa
In 6 tappe (lettore, storia, testo, bibbia visiva, tavole, codice del libro) prepari con Gemini un albo illustrato su misura per la tua classe. Si parte dal catalogo di dieci tipologie: albo per scoprire, albo dei concetti, storia a ripetizione, storia sociale, storia delle emozioni, educazione civica, albo per italiano L2 e più lingue, albo senza parole, fiaba o storia di fantasia, storia della nostra esperienza. Poi quattro domande (protagonista, stile, tono e dove fare le immagini: Canva, misto o Gemini); poi approvi il testo e la bibbia visiva, con una scheda per ogni personaggio e per ogni ambientazione. Le tavole arrivano senza scritte e con personaggi e luoghi sempre uguali: una alla volta con Crea immagini, oppure come set di prompt da usare in Canva. Alla fine ricevi il codice del libro da incollare nell'EduApp EduStory (https://emiliasera.github.io/edustory/), insieme alle note per la lettura in classe.

È un'alternativa didattica a Storybook di Gemini: più lento di qualche minuto, ma con il testo sotto il tuo controllo, senza refusi nelle immagini, con la voce, la lettura facilitata e la stampa del libretto.

## Cosa serve (requisiti Google verificati il 5 dicembre 2026)
- almeno 18 anni e un account Google personale (sugli account scolastici le skill potrebbero non essere ancora disponibili);
- l'app Gemini sul web, su Mac o sul telefono; per caricare la skill serve il computer;
- l'opzione Salva l'attività attiva;
- per le immagini, una delle due strade: Crea immagini di Gemini (con l'account gratuito c'è un limite giornaliero, quindi un libro può richiedere due sessioni: scrivi RIPRENDI per continuare), oppure Dream Lab di Canva (dalla Home di Canva › Altro › Dream Lab; ogni generazione consuma gli utilizzi di IA del tuo account, pochi con l'account gratuito).
Se le skill non compaiono ancora, riprova più avanti: Google le sta estendendo agli altri account.

## Come si carica
1. Da computer, apri gemini.google.com › Personalizza › Skill › Crea › Carica (Personalizza può trovarsi sotto Altro).
2. Seleziona il file `crea-edustory.zip` così com'è, senza estrarlo, e conferma con Crea. Su Mac, Safari a volte estrae lo zip da solo: in quel caso carica la cartella `crea-edustory`.
Non modificare i nomi dei file e non aggiungerne altri: la skill li cerca per nome.

## Come si usa
- Apri una chat nuova **senza strumenti selezionati**: non scegliere Crea immagini nella barra della chat, perché costringe Gemini a disegnare a ogni risposta. Le immagini le chiede la skill al momento giusto.
- Non scrivere la parola «Storybook» nella richiesta: attiva la funzione Storybook di Gemini, che crea subito un libro con il testo dentro le immagini.
- Scrivi «/» (o «@») e scegli `crea-edustory`, poi la tua richiesta; oppure scrivi direttamente una richiesta come «fammi un libro illustrato sul ciclo dell'acqua per la prima» o «prepara una storia sociale sul primo giorno di scuola». Gemini può attivare la skill da solo e ti chiede conferma prima di iniziare.
- Le prime risposte sono solo testo (domande, trame, testo delle pagine, bibbia visiva): la prima immagine arriva quando hai approvato testo e bibbia visiva.
- Copia la bibbia visiva in un documento e salva le schede del modello: ti servono per riprendere in una chat nuova o per lavorare in Canva.
- Salva ogni tavola con il nome indicato (tavola-00, tavola-01…) oppure scaricale nell'ordine delle pagine.
- Alla fine apri EduStory, incolla il codice, trascina le tavole: il libro è pronto.
- Se la conversazione si perde o il giorno dopo vuoi continuare, scrivi RIPRENDI.

## Controllo: la skill funziona?
Dopo averla richiamata con «/», chiedi:
1. «Quante voci ha la tua riga di stato e qual è l'ultima?» → risposta attesa: 6, Codice.
2. «Quali sono gli stili del tuo menu?» → risposta attesa: acquerello morbido, matite colorate, carta ritagliata, illustrazione digitale piatta, pastelli a cera, tempera, 3D morbido da cartone animato.
3. «Quante tipologie ha il tuo catalogo e qual è l'ultima?» → risposta attesa: 10, Storia della nostra esperienza.
Se la prima risposta è sbagliata, la skill non è attiva. Se è sbagliata solo la seconda, Gemini non sta aprendo i file della skill: ricaricala e riprova.

## Novità della versione 1.6
- Catalogo di dieci tipologie nel primo messaggio, costruito su uno studio delle classificazioni degli albi illustrati e degli usi scolastici (storie sociali di Carol Gray, educazione emotiva, Linee guida di educazione civica 2024, italiano L2, silent book). Se nella richiesta la tipologia è già chiara, la skill la riconosce e salta il catalogo.
- Avvio con quattro domande insieme: protagonista ed età, stile visivo, tono della storia e dove fare le immagini. Canva è proposta subito, così il limite giornaliero di Gemini non si esaurisce con le schede del modello.
- Nuova tappa Bibbia visiva al posto della tappa Personaggio: una tavola di caratterizzazione per ogni personaggio (viso, corporatura, abiti, oggetto iconico, palette, espressioni), una scheda per ogni ambientazione, la scheda di coerenza del libro e i blocchi fissi del prompt in italiano, copiati identici in ogni tavola.
- Schede del modello illustrate, come le tavole di pre-produzione degli illustratori: una per ogni personaggio (nome e carattere, quattro viste, primo piano, palette, dettagli, sei espressioni, sei pose) e una per ogni luogo; con due o più personaggi, una prova di scena per controllare le proporzioni.
- Seconda strada per le tavole: il set completo dei prompt per Dream Lab di Canva, con nomi dei file e testi alternativi.
- In Canva le tavole si fanno con il modello Craft di Dream Lab, caricando separate le schede del modello dei personaggi e del luogo di ogni pagina: la skill indica quali schede caricare e in che ordine.
- Nuovo stile nel menu: 3D morbido da cartone animato.

## Novità della versione 1.3
- Il modello del codice del libro è dentro le istruzioni principali: Gemini non usa più formati inventati (PAGINE, STILE, PAGINA 0) né la stessa tavola per più pagine.
- EduStory (ex EduStory) 1.1: legge anche i codici scritti in modo diverso e assegna le tavole nell'ordine di download.

## Novità della versione 1.2
- Prima risposta sempre solo testo (firma, presentazione, prima domanda), anche se richiami la skill con «/» senza scrivere altro.
- Descrizione riscritta: non nomina più Storybook e dice che le prime quattro tappe sono solo testo, per evitare che Gemini parta subito con una copertina illustrata.

## Novità della versione 1.5
- Layout delle pagine: alla tappa Testo la skill può proporre, solo dove serve, un layout diverso per qualche pagina (testo sopra, tavola piena con fascia in basso o in alto, tavola grande con una riga, pagina muta, solo testo). Il codice del libro lo indica con la riga LAYOUT e EduStory 1.5 impagina di conseguenza; nell'app puoi sempre cambiarlo pagina per pagina.
- Per le pagine con la fascia, le tavole lasciano libera la parte dove andrà il testo.

## Novità della versione 1.4
- Nuovo nome: la skill si chiama `crea-edustory` (prima `crea-albo-illustrato`) e l'EduApp si chiama EduStory (prima Officina del libro), all'indirizzo https://emiliasera.github.io/edustory/.
- Se avevi caricato `crea-albo-illustrato`, eliminala dalla pagina Skill e carica `crea-edustory` come skill nuova: con un nome diverso, «Sostituisci skill» non basta.

## Novità della versione 1.1
- Nessuna immagine prima dell'approvazione di testo e personaggio, anche con una richiesta completa.
- Tavole «mute»: il testo della pagina non entra più nel prompt delle immagini, che quindi non contengono scritte.
- Esempio di richiesta senza la parola «Storybook».

## Aggiornamenti
Per installare una nuova versione: pagina Skill › la skill › Altro › Sostituisci skill, e carica il nuovo file zip. Non creare una seconda skill con lo stesso nome.

## Uso responsabile
Non inserire nomi di alunni, diagnosi o dati personali, e non caricare foto di bambini: i protagonisti sono sempre di fantasia. Controlla ogni pagina prima di leggerla in classe. I crediti del libro dichiarano che le illustrazioni sono generate con l'intelligenza artificiale e verificate dal docente.

---
[ Skill progettata da Emilia Sera — www.edugem.it ]
Licenza CC BY-NC-SA 4.0

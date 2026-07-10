# Sovranità digitale — perché la tua AI deve restare a casa tua

> Un piccolo manifesto pratico di **[SudoWAI](https://sudowai.com)** (Livorno) per negozianti,
> artigiani e piccole attività. Niente ideologia: fatti, fonti e una scelta tecnica.

---

## Il paradosso che nessuno ti spiega

Se sei un commerciante, oggi vivi dentro una **contraddizione europea**:

- Da un lato il **GDPR** ti obbliga a mille cautele sui dati dei tuoi clienti — informative,
  consensi, registri. Giustissimo: sono dati personali.
- Dall'altro, la stessa UE discute da anni una norma — il **Regolamento CSAR**, soprannominato
  *"Chat Control"* — che vorrebbe **scansionare i messaggi privati di tutti** (testi, **foto e
  video**) tramite *scansione lato-client*: un controllo eseguito **sul tuo telefono, prima ancora
  che il messaggio venga cifrato**.

Tradotto: ti multano se giri l'email di un cliente senza consenso, ma vorrebbero un occhio dentro
ogni chat. Qualunque cosa se ne pensi, una lezione è chiara per chi fa impresa: **più i tuoi dati
stanno lontano da te, meno li controlli.**

## Non è una teoria del complotto: è nei fatti

Non serve immaginare oscuri burattinai. Bastano i documenti pubblici e chi si è opposto:

- **502 scienziati e crittografi** hanno firmato un appello: indebolire la cifratura per scansionare
  i messaggi **indebolisce la sicurezza di tutti**, non solo dei malintenzionati.
- **Signal** (la presidente Meredith Whittaker) ha dichiarato che **lascerebbe il mercato UE** se la
  scansione lato-client diventasse obbligatoria.
- Il **Comitato europeo per la protezione dei dati (EDPB/EDPS)** ha emesso **più pareri contrari**
  dal 2023.
- Il **9 luglio 2026** il Parlamento UE **non è riuscito a bocciarla** per una manciata di voti: la
  proposta è tornata al Consiglio. **La partita è aperta proprio adesso.**
- L'esenzione ePrivacy che permetteva la scansione "volontaria" è **scaduta il 3 aprile 2026**.

Lo stato è incerto e in movimento. Ma la direzione del vento — per un piccolo imprenditore — è un
buon momento per farsi una domanda semplice: **dove finiscono i dati della mia attività e dei miei
clienti?**

## La risposta di SudoWAI: AI **locale**, per architettura

Noi facciamo software con intelligenza artificiale per negozi e ristoranti — **[SmartShop](https://github.com/alessiom18/smartshop)**,
l'assistente **Serena**, il motore **M.A.R.C.O.** — con una regola non negoziabile:

**i modelli AI girano in locale** (Ollama/Gemma) sul nostro server in Italia o, nella versione
*Local*, **direttamente sul computer del negozio**. I dati dei tuoi clienti **non vengono spediti a
OpenAI, Google o altri cloud di terzi** per essere elaborati.

Non è una promessa di marketing: è **come è costruito**. La privacy "per architettura" non dipende
dalla buona volontà di un fornitore lontano — dipende da *dove gira il calcolo*. Se gira a casa tua,
è a casa tua.

### "Ma un modello locale sarà scarso, no?"

È la domanda giusta — e ce la siamo posta sul serio, con i numeri. Abbiamo provato **40 modelli
linguistici in locale su oltre 2000 compiti veri** di un gestionale, con giudice cieco e dati grezzi
pubblici:

👉 **[github.com/alessiom18/local-llm-benchmark](https://github.com/alessiom18/local-llm-benchmark)**
— *"Non esiste il modello migliore"*.

La sintesi: per il lavoro reale di un'attività, **un buon modello locale basta e avanza**. Non ti
serve spedire i tuoi dati dall'altra parte del mondo per avere un'AI utile.

Quindi: l'AI locale **funziona** (lo dimostra il benchmark) **e ti protegge** (lo dimostra il buon
senso, oltre che il dibattito su Chat Control). Le due cose insieme sono il punto.

## Cosa puoi fare, concretamente

- **Chiediti dove gira l'AI** che usi in azienda. Se la risposta è "un cloud americano", i tuoi dati
  ci passano.
- **Preferisci soluzioni local-first** e self-hosted, soprattutto per i dati dei clienti.
- **Tieniti informato** su Chat Control/CSAR: non è ancora legge, e la voce pubblica conta.

## Chi siamo

**SudoWAI** — Livorno. Software e AI **in locale, senza Big Tech**, per chi lavora davvero.
Ecosistema: SmartShop (gestionale), Serena (assistente), M.A.R.C.O. (motore AI).
🔗 [sudowai.com](https://sudowai.com) · [SmartShop](https://github.com/alessiom18/smartshop) ·
[il benchmark](https://github.com/alessiom18/local-llm-benchmark)

---

### Fonti
- AI Act, obblighi di trasparenza (Reg. UE 2024/1689, art. 50) — applicabili dal 2 agosto 2026.
- Stato Chat Control / CSAR, luglio 2026 — voto del Parlamento UE del 9/7/2026; ritorno al Consiglio.
- Appello dei 502 scienziati sulla scansione lato-client e la cifratura.
- Posizione di Signal (Meredith Whittaker) sull'uscita dall'UE.
- Pareri EDPB/EDPS sul CSAR (2023–2026).

*Questo documento è divulgativo e riflette lo stato del dibattito a luglio 2026; non è una consulenza
legale. I riferimenti normativi vanno verificati nelle fonti ufficiali.*

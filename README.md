# Cassa Festa

App di una sola pagina (`index.html`) per sapere chi ha già pagato la festa, partendo solo dai numeri di telefono.
I telefoni collegati si aggiornano in tempo reale tramite un database Firebase gratuito.

## 1. Pubblicare l'app (una volta)
Repository → **Settings → Pages** → Source: "Deploy from a branch", scegli il branch e la cartella `/ (root)` → Save.
Dopo un minuto l'app è su `https://<utente>.github.io/<repository>/`.

## 2. Creare il database (una volta, ~5 minuti, gratis)
1. Vai su https://console.firebase.google.com e accedi con un account Google.
2. **Crea un progetto** (nome a piacere, Google Analytics si può disattivare).
3. Nel menu a sinistra: **Build → Realtime Database → Crea database**. Posizione: Europa (`europe-west1`). Modalità: **bloccata**.
4. Scheda **Regole**: sostituisci tutto con questo e premi **Pubblica**:
   ```json
   {
     "rules": {
       "feste": {
         "$festa": { ".read": true, ".write": true }
       }
     }
   }
   ```
   Si può leggere/scrivere una festa solo conoscendo il suo codice segreto (16 caratteri casuali, contenuto nel link).
   Non è possibile elencare le feste esistenti.
5. In alto nella scheda **Dati** c'è l'indirizzo del database, tipo
   `https://nome-progetto-default-rtdb.europe-west1.firebasedatabase.app`. Copialo.

## 3. Usare l'app
1. Al primo avvio ognuno scrive il **proprio nome o soprannome** (si può cambiare toccando 👤 in alto).
2. **Gestione** → incolla l'indirizzo del database → **Crea festa online** (lo fa solo l'organizzatore).
3. **Dal sondaggio WhatsApp**: apri il sondaggio → Visualizza voti → fai gli screenshot della lista del Sì
   (anche sovrapposti) → Gestione → **📷 Carica screenshot** e selezionali tutti. L'app legge i numeri dalle immagini
   (direttamente sul telefono, le foto non vengono mandate da nessuna parte) e ti fa controllare l'elenco.
   Chi è salvato in rubrica compare su WhatsApp solo col nome: quelli vanno aggiunti a mano.
   **Aggiungi numeri**: incolla qualsiasi testo che contiene numeri, oppure carica un file
   (contatti `.vcf`, chat WhatsApp `.txt`, Excel salvato come `.csv`; su Android c'è anche **Dalla rubrica**).
   L'app mostra i numeri trovati e scegli quali aggiungere.
4. **Condividi link** e mandalo su WhatsApp a chi deve usare l'app: chi lo apre è collegato alla stessa lista.
5. **Ingresso**: si cercano le ultime cifre del numero → ✅ pagato / 🟡 parziale / ❌ da pagare.
   - **Incassa** registra il resto in contanti a nome di chi sta usando il telefono.
   - **Modifica** permette di registrare un importo diverso o un bonifico, e di annullare un pagamento sbagliato (✕).
6. **Riepilogo**: totale incassato, quanto manca, contanti e bonifici, quanti contanti ha in mano ciascuno
   e l'elenco degli ultimi pagamenti con chi li ha incassati.

Ogni pagamento è salvato separatamente con importo, tipo, chi l'ha incassato e quando:
più persone possono incassare contemporaneamente senza sovrascriversi.
Se un telefono perde la connessione può continuare a lavorare: le modifiche partono appena torna la rete.

**Esporta Excel (CSV)** scarica due file: la lista delle persone con quanto hanno pagato,
e l'elenco di tutti i pagamenti con chi li ha incassati.

### Chi guida 🚗
In **Gestione → Prezzi** si imposta il "Prezzo per chi guida" (lasciarlo vuoto se non è previsto).
All'ingresso, su ogni persona compare il pulsante **🚗 Guida?**: chi vede la persona arrivare in macchina lo preme
e il prezzo da pagare si abbassa subito. Se aveva già pagato il prezzo pieno con bonifico, l'app mostra
**↩️ Restituisci X €** e registra la restituzione a nome di chi la fa.

Tutti possono cambiare i prezzi: ogni modifica chiede conferma e finisce in cronologia (chi, quando, da quanto a quanto).

Nella **cronologia** ogni evento si può toccare: un pagamento si può **correggere** (importo o contanti/bonifico),
**annullare** o, se era stato annullato, **ripristinare**; si può togliere o rimettere "guida" e riportare un prezzo
al valore precedente. Ogni correzione resta in cronologia con chi l'ha fatta e quando.

Un pagamento annullato non sparisce: resta nella cronologia barrato, con chi l'ha annullato e quando.

## Organizzatore
Chi crea la festa online è l'**organizzatore** e riceve un **PIN di 6 cifre** (visibile sempre in Gestione).
Solo l'organizzatore può: cancellare tutta la lista, eliminare una persona, caricare un backup
(cioè rimettere la lista com'era in un file salvato prima con "Scarica backup": serve solo in caso di disastro).
Tutti gli altri possono aggiungere numeri, cambiare i prezzi, segnare chi guida, incassare, registrare bonifici e annullare pagamenti (che restano in cronologia).
Per gestire la festa da un altro telefono: apri il link, vai in Gestione e inserisci il PIN.

> Il blocco è dentro l'app: basta per evitare errori e pasticci, ma chi ha il link e sa programmare
> potrebbe comunque modificare il database. Manda il link solo a persone di cui ti fidi.

## Aggiungere l'app alla schermata Home
- **iPhone:** apri l'app in **Safari** → tasto **Condividi** (quadrato con la freccia in su) → **Aggiungi alla schermata Home** → Aggiungi.
- **Android:** apri l'app in **Chrome** → menu **⋮** → **Aggiungi a schermata Home**.

Fallo **dopo** esserti collegato alla festa (in alto deve esserci "🟢 sincronizzato"): l'indirizzo contiene il codice
della festa, così l'icona si collega da sola. Su iPhone l'app della Home ha una memoria separata da Safari:
la prima volta chiede di nuovo il nome e, per l'organizzatore, va reinserito il PIN in Gestione.

## Aggiornamenti dell'app
I dati (numeri, pagamenti, prezzi) stanno nel database Firebase, non nel codice: quando l'app viene aggiornata
non si perde niente. Basta chiudere e riaprire l'app (o ricaricare la pagina) per avere la versione nuova.

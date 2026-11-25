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
1. Apri l'app → **Gestione** → incolla l'indirizzo del database → **Crea festa online**.
2. **Aggiungi numeri**: incolla qualsiasi testo che contiene numeri, oppure carica un file:
   - contatti esportati dalla rubrica (`.vcf`): vengono presi anche i nomi;
   - una chat WhatsApp esportata (`.txt`);
   - un foglio Excel salvato come `.csv`;
   - su Android con Chrome c'è anche il pulsante **Dalla rubrica**.
   L'app mostra i numeri trovati e scegli quali aggiungere.
3. Quando arriva un bonifico: cerca il numero → **Modifica** → "Pagato con bonifico".
4. **Condividi link per l'ingresso** e mandalo su WhatsApp. Chi lo apre è collegato alla stessa lista.
5. All'ingresso si cercano le ultime cifre del numero: ✅ pagato / 🟡 parziale / ❌ da pagare. "Incassa" segna i contanti.

Se un telefono perde la connessione può continuare a lavorare: le modifiche partono appena torna la rete
(in alto compare "🟡 N modifiche da inviare").

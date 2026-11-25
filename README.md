# Cassa Festa

App di una sola pagina (`index.html`) per sapere chi ha già pagato la festa, partendo solo dai numeri di telefono.

## Come si usa
1. **Gestione → Importa numeri**: incolla un numero per riga (facoltativi: nome e quanto ha già pagato col bonifico, separati da `,` o `;`).
2. Quando arriva un bonifico, cerca il numero e su **Modifica** inserisci l'importo nel campo "Pagato con bonifico".
3. **Gestione → Condividi**: manda il link su WhatsApp a chi sta all'ingresso. Aprendolo, si ritrova la lista sul suo telefono.
4. **Ingresso**: si cercano le ultime cifre del numero e si vede subito ✅ pagato / 🟡 parziale / ❌ da pagare. Con "Incassa" si segnano i contanti.

I dati restano salvati sul telefono (nel browser), non vengono mandati a nessun server.
Il link contiene la lista dentro l'indirizzo: se dopo segni altri bonifici, rimanda un link nuovo.

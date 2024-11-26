# PROTOCOLLO PER COMUNICAZIONE CHAT

## INIZIO COMUNICAZIONE
1. Il server attende le connessioni da parte di un client sulla porta `3000`. <br />
   Il client si connette al server sulla porta `3000`.
2. Appena un client arriva/accede il server avvia un thread per gestirlo e attende l'invio del nome che il client ha scelto<br />
   Il client invia il suo nome come stringa.
3. Se il nome è già presente o è non accettabile si invia `KO` e si attende l'invio di un altro nome, altrimenti si invia `OK`.<br />
   Il client attende una risposta dal server (`OK` => tutto ok si può procedere normalmente) o (`KO` => il nome è già presente o non valido. 
   si ritorna al punto 2).

## COMUNICAZIONE ORDINARIA

Il server attende una richiesta dal client

Il client invia `P-` per visualizzare le persone connesse.<br />
Il server risponde inviando una stringa che inizia con `USERS:` con tutti i nomi delle persone separati da `;`.<br />
Il client attende i dati `<string>`.


***


Il client invia `SP- <destinatario>; <messaggio>` per inviare al `<destinatario>` il `<messaggio>`.<br />
Il server risponde `OK` se l'invio è andato a buon fine, e `NONE` se non è stato trovato il destinatario.


***

Il client invia `ST- <messaggio>` per inviare a tutti il messaggio.<br />
Il server risponde `OK` se l'invio è andato a buon fine.

***

Il client invia `VP- <destinatario>` per vedere i messaggi scambiati con `<destinatario>`.<br />
Il server risponde inviando una stringa con tutti i messaggi della chat con il prefisso `CRON:`, separati da `-++-`.Invia `NONE` se non ci sono messaggi.<br />
Il client attende i messaggi `<string>` o `NONE`.

***

Il client invia `VT- ` per vedere i messaggi scambiati nella chat globale.<br />
Il server risponde inviando una stringa con tutti i messaggi della chat con il prefisso `CRON:`, separati da `-++-`. Invia `NONE` se non ci sono messaggi.<br />
Il client attende i messaggi `<string>` o `NONE`.

***

Il client invia `EXIT-` per chiudere la connessione.<br />
Il server dovrà rispondere con un `OK` per conferma<br />
Il server e il client chiudono la connessione.
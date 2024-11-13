# PROTOCOLLO PER COMUNICAZIONE CHAT

## INIZIO COMUNICAZIONE
1. Il server attende le connessioni da parte di un client sulla porta `3000`. <br />
   Il client si connette al server sulla porta `3000`.
2. Appena un client arriva/accede il server avvia un thread per gestirlo e attende l'invio del nome che il client ha scelto<br />
   Il client invia il suo nome come stringa.
3. Se il nome è già presente si invia `KO` e si attende l'invio di un altro nome, altrimenti si invia `OK`.<br />
   Il client attende una risposta dal server (`OK` => tutto ok si può procedere normalmente) o (`KO` => il nome è gia presente si ritorna al punto 2).

## COMUNICAZIONE ORDINARIA

Il server attende una richiesta dal client

Il client invia `P-` per visualizzare le persone connesse, `G-` per i gruppi.<br />
Il server risponde inviando uno per uno i nomi `<string>` delle persone/gruppi, e invia `;` per indicare non sono presenti altri gruppi/persone e il client non deve più attendere dati.<br />
Il client attende dati `<string>` fino a che non riceve `;`


***


Il client invia `SP- <destinatario>; <messaggio>` per inviare al `<destinatario>` il `<messaggio>`.<br />
Il server risponde `OK` se l'invio è andato a buon fine, `KO` se c'è stato un problema e `NONE` se non è stato trovato il destinatario.


***


Il client invia `SG- <gruppo>; <messaggio>` per inviare al `<gruppo>` il `<messaggio>`.<br />
Il server risponde `OK` se l'invio è andato a buon fine, `KO` se c'è stato un problema e `NONE` se non è stato trovato il destinatario.

***

Il client invia `ST- <messaggio>` per inviare a tutti il messaggio.<br />
Il server risponde `OK` se l'invio è andato a buon fine, `KO` se c'è stato un problema.

***

Il client invia `RENAME- <nome>` per rinominarsi (vedi punto 3).<br />
Il server risponde `OK` se il nome il nome è stato cambiato con successo, `KO` se il nome è già preso.

***

Il client invia `RENAMEG- <nomeGruppo>; <nuovoNome>` per rinominare il gruppo (`OK` esisteva, rinominato; `KO` non trovato o (vedi punto 3)).<br />
Il server risponde `OK` se il nome il nome è stato cambiato con successo, `KO` se il nome è già preso e `NONE` se il gruppo non viene trovato.

***

Il client invia `ADD- <nomeGruppo>` per creare un gruppo (vedi punto 3 per capire controllo fatto).<br />
Il server risponde `OK` se il grupppo è stato creato con successo, `KO` se il gruppo esiste già.

***

Il client invia `REMOVE- <nomeGruppo>` per eliminare un gruppo e attende di sapere se il gruppo esiste o no (`OK` esisteva, eliminato; `KO` non trovato).<br />
Il server risponde `OK` se il nome il gruppo è stato rimosso con successo, `KO` se c'è un problema e `NONE` se il gruppo non viene trovato.

***

Il client invia `VP- <destinatario>` per vedere i messaggi scambiati con `<destinatario>`.<br />
Il server risponde inviando una serie di messaggi terminante con `;`. Invia altrimenti `NONE` se il destinatario non viene trovato.<br />
Il client attende messaggi `<string>` fino a che non riceve o `NONE`(verrebbe mandato solo questo) o `;`.

***

Il client invia `VG- <gruppo>` per vedere i messaggi scambiati con `<gruppo>`.<br />
Il server risponde inviando una serie di messaggi terminante con `;`. invia altrimenti `NONE` se il destinatario non viene trovato.<br />
Il client attende messaggi `<string>` fino a che non riceve o `NONE`(verrebbe mandato solo questo) o `;`.

***

Il client invia `VT-` per vedere i messaggi scambiati nella chat comune.<br />
Il server risponde inviando una serie di messaggi terminante con `;`.<br />
Il client attende messaggi `<string>` fino a che non riceve `;`.

***

Il client invia `EXIT-` per chiudere la connessione.<br />
Il server chiude la connessione.
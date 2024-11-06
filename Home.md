# PROTOCOLLO PER COMUNICAZIONE CHAT

## INIZIO COMUNICAZIONE CLIENT
1. Il client si connette al server sulla porta `3000`.
2. Il client invia il suo nome come stringa.
3. Il client attende una risposta dal server (`OK` => tutto ok si può procedere normalmente) o (`KO` => il nome è gia presente si ritorna al punto 2).

## COMUNICAZIONE ORDINARIA CLIENT

Il client invia `P` per visualizzare le persone connesse, `G` per i gruppi.

Il client invia `SP <destinatario>; <messaggio>` per inviare al `<destinatario>` il `<messaggio>`.

Il client invia `SG <gruppo>; <messaggio>` per inviare al `<gruppo>` il `<messaggio>`.

Il client invia `ST <messaggio>` per inviare a tutti il messaggio.

Il client invia `RENAME <nome>` per rinominarsi (vedi punto 3).

Il client invia `RENAMEG <nomeGruppo> <nuovoNome>` per rinominare il gruppo (`OK` esisteva, rinominato; `KO` non trovato o (vedi punto 3)).

Il client invia `ADD <nomeGruppo>` per creare un gruppo (vedi punto 3 per capire controllo fatto).

Il client invia `REMOVE <nomeGruppo>` per eliminare un gruppo e attende di sapere se il gruppo esiste o no (`OK` esisteva, eliminato; `KO` non trovato).

Il client invia `VP <destinatario>` per vedere i messaggi scambiati con `<destinatario>`.

Il client invia `VG <gruppo>` per vedere i messaggi scambiati con `<gruppo>`.

Il client invia `VT` per vedere i messaggi scambiati nella chat comune.

Il client invia `EXIT` per chiudere la connessione.

## INIZIO COMUNICAZIONE SERVER
1. Il server attende le connessioni da parte di un client sulla porta `3000`.
2. Appena un client arriva/accede il server avvia un thread per gestirlo e attende l'invio del nome che il client ha scelto
3. Se il nome è già presente si invia `KO` e si attende l'invio di un altro nome, altrimenti si invia `OK`.

## COMUNICAZIONE ORDINARIA SERVER
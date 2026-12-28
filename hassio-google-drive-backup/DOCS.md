# Home Assistant Google Drive Backup (Sweetplace)

Home Assistant Google Drive Backup fa i backup di Home Assistant e li carica su Google Drive. Questo add-on è la copia
di Sweetplace dell'add-on omonimo di Stephen Beechen. Fa i backup della TUA casa.

La copia contiene la stessa applicazione dell'autore, versione 0.112.1, senza modifiche. Cambiano solo quattro cose: il
nome, il numero di versione, le architetture e l'immagine da cui Home Assistant la scarica, che è quella di Sweetplace.
Il numero di versione è la versione dell'autore più la revisione della copia: `0.112.1.1` è la prima revisione sulla
0.112.1. Le architetture sono due, `aarch64` e `amd64`: l'autore ne dichiara altre, per le quali Sweetplace non costruisce
l'immagine.

## L'interfaccia

L'add-on ha una sua interfaccia: il pannello «Backups» nella barra laterale di Home Assistant. Da lì si vedono i backup
e si cambiano le impostazioni. Chi preferisce può cambiare le opzioni anche dalla pagina dell'add-on in Home Assistant.

## Dove stanno i dati

L'add-on tiene i suoi dati nel suo spazio, la cartella `/data` dell'add-on. Lì c'è, fra le altre cose, il collegamento a
Google Drive. Ogni add-on ha il suo spazio: questa copia non vede quello dell'add-on dell'autore, e l'add-on dell'autore
non vede il suo. I backup di Home Assistant stanno dove li tiene Home Assistant.

## La migrazione

La migrazione è l'operazione con cui l'assistenza di Sweetplace porta la TUA casa dall'add-on dell'autore a questa
copia. La fa l'assistenza, a nome tuo: tu non devi installare, avviare o fermare niente. Mentre dura, l'assistenza:

1. installa questa copia, con le opzioni che l'add-on dell'autore aveva, salvo tre che mette al sicuro finché il
   collegamento a Google Drive non è rifatto: il caricamento su Google Drive spento (`enable_drive_upload`), la
   cancellazione dopo il caricamento spenta (`delete_after_upload`) e la cancellazione dei backup ignorati spenta
   (`delete_ignored_after_days` a `0`). Con il collegamento, l'assistenza rimette i valori che avevi;
2. controlla che Home Assistant non abbia un lavoro in corso, per esempio un backup: se c'è, la migrazione si ferma e va
   rifatta quando il lavoro è finito;
3. ferma l'add-on dell'autore e solo dopo avvia questa copia: i due add-on non girano mai insieme, perché ognuno
   farebbe i suoi backup e cancellerebbe i vecchi con le proprie regole;
4. controlla che la copia risponda, e la imposta perché parta insieme a Home Assistant.

La migrazione non parte se l'add-on dell'autore tiene `0` backup in Home Assistant (`max_backups_in_ha`): senza la
cancellazione dopo il caricamento, questa copia non ne cancellerebbe mai uno, e lo spazio si riempirebbe. L'assistenza
ti chiede prima quanti backup tenere.

L'add-on dell'autore resta installato e fermo. Se la migrazione non riesce, l'assistenza di Sweetplace può riportare la
TUA casa all'add-on dell'autore.

### Il collegamento a Google Drive va rifatto

Dopo la migrazione il collegamento a Google Drive va rifatto. Il collegamento dell'add-on dell'autore sta nel suo
spazio, e questa copia non lo vede: parte senza collegamento. Lo rifà l'assistenza di Sweetplace, a nome tuo.

Finché il collegamento non è rifatto, i backup programmati continuano, ma restano solo sulla TUA casa e non vanno su
Google Drive: per questo la migrazione installa la copia con il caricamento su Google Drive spento
(`enable_drive_upload`), e con le altre due opzioni messe al sicuro (sopra). Se la TUA casa si rompe prima che il
collegamento sia rifatto, quei backup si perdono.

## Opzioni

Le opzioni sono quelle dell'autore, con gli stessi valori di partenza. Le principali:

| Opzione | A cosa serve | Valore di partenza |
|---|---|---|
| `max_backups_in_ha` | quanti backup tenere in Home Assistant prima di cancellare i più vecchi; `0` per non cancellarli mai | `4` |
| `max_backups_in_google_drive` | quanti backup tenere su Google Drive prima di cancellare i più vecchi; `0` per non cancellarli mai | `4` |
| `days_between_backups` | ogni quanti giorni fare un backup; `0` per spegnere i backup automatici | `3` |
| `enable_drive_upload` | se i backup nuovi vanno anche su Google Drive | acceso; spento dopo una migrazione |

Le impostazioni dell'interfaccia dell'add-on hanno un campo per la maggior parte delle opzioni, ma non per tutte: per
esempio non c'è un campo per `log_level` né per `port` (la porta del server aggiuntivo). Le opzioni senza campo si
cambiano solo dalla pagina dell'add-on in Home Assistant. Fanno eccezione `exclude_folders` ed `exclude_addons`: non
hanno un campo, ma si impostano dalle liste di cartelle e di add-on della sezione «Partial Backups» delle impostazioni.

Nella pagina dell'add-on in Home Assistant ogni opzione ha il nome che le dà l'interfaccia dell'autore o, dove
l'interfaccia non ha un'etichetta che basti da sola, un nome formato dal nome dell'opzione. La descrizione c'è solo
dove l'autore l'ha scritta. I testi sono in inglese, perché sono quelli dell'autore.

## Documentazione dell'autore

Per capire cosa fa l'add-on e per le domande più comuni, la documentazione è quella dell'autore:

- il progetto, il README e le domande frequenti: <https://github.com/sabeechen/hassio-google-drive-backup>.

## Supporto

Le domande sull'uso dell'add-on si fanno con la documentazione dell'autore. Le domande su questa copia e sulla TUA casa
si fanno all'assistenza di Sweetplace.

## Licenza

La copia ha la licenza MIT dell'add-on dell'autore (Copyright (c) 2023 Stephen Beechen). Il testo completo è in
`LICENSE.md`, nella stessa cartella.

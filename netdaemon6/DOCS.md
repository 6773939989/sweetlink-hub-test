# NetDaemon V6 (Sweetplace)

NetDaemon permette di scrivere in C# le automazioni di Home Assistant. Questo add-on è la copia di Sweetplace
dell'add-on NetDaemon V6 (.NET 10) di net-daemon. Fa girare il Core Sweetplace, il motore di automazioni della
TUA casa.

La copia contiene la stessa applicazione dell'autore, versione 26.43.1, senza modifiche. Cambiano solo quattro
cose: il nome, il numero di versione, le architetture e l'immagine da cui Home Assistant la scarica, che è quella
di Sweetplace. Il numero di versione è la versione dell'autore più la revisione della copia: `26.43.1.1` è la
prima revisione sulla 26.43.1.

## Dove stanno i dati

Il Core Sweetplace sta nella cartella `/config/netdaemon6`, dentro la cartella di configurazione di Home
Assistant. L'add-on la monta in lettura e scrittura. I dati non stanno nello spazio dell'add-on: per questo la
migrazione non ha dati da spostare, e l'add-on dell'autore e questa copia leggono la stessa cartella.

## La migrazione

La migrazione è l'operazione con cui l'assistenza di Sweetplace porta la TUA casa dall'add-on NetDaemon
dell'autore a questa copia. La fa l'assistenza, a nome tuo: tu non devi installare, avviare o fermare niente. Mentre dura, l'assistenza:

1. fa una copia di sicurezza della cartella `/config/netdaemon6`, con il nome `/config/netdaemon6.migration`;
2. ferma l'add-on dell'autore e solo dopo avvia questa copia sulla stessa cartella: i due add-on non girano mai
   insieme, perché il Core Sweetplace girerebbe due volte e le automazioni partirebbero doppie;
3. controlla che il Core Sweetplace risponda dalla copia, e toglie la copia di sicurezza.

L'add-on dell'autore resta installato e fermo. Se la migrazione non riesce, l'assistenza di Sweetplace può
riportare la TUA casa all'add-on dell'autore.

## Opzioni

Le opzioni sono quelle dell'autore, con gli stessi valori di partenza. Durante la migrazione l'assistenza porta
sulla copia le opzioni che l'add-on dell'autore aveva.

| Opzione | A cosa serve | Valore di partenza |
|---|---|---|
| `log_level` | il livello minimo dei messaggi nel registro: `trace`, `debug`, `information`, `warning`, `error` o `critical` | `information` |
| `app_config_folder` | la cartella del Core Sweetplace. Lasciala com'è | `/config/netdaemon6` |
| `app_assembly` | facoltativa: l'assembly eseguibile da avviare | vuota |
| `mqtt_host`, `mqtt_port`, `mqtt_username`, `mqtt_password` | facoltative: il broker MQTT. Con l'add-on Mosquitto installato si trovano da sole. Un broker MQTT serve alle app che usano la Entity Management API | porta `1883` |
| `mqtt_discovery_prefix` | facoltativa: il prefisso dell'integrazione MQTT di Home Assistant | `homeassistant` |
| `mqtt_use_tls` | facoltativa: se la connessione MQTT usa TLS | `false` |
| `mqtt_allow_untrusted_certificates` | facoltativa: con TLS acceso, accetta anche certificati non fidati | `false` |

## Documentazione di NetDaemon

Per scrivere o capire le automazioni, la documentazione è quella dell'autore:

- la documentazione: <https://netdaemon.xyz>;
- il progetto: <https://github.com/net-daemon/netdaemon>;
- le novità di ogni versione: <https://github.com/net-daemon/netdaemon/releases>.

## Supporto

Le domande sull'uso di NetDaemon si fanno con la documentazione dell'autore. Le domande su questa copia e sulla
TUA casa si fanno all'assistenza di Sweetplace.

## Licenza

La copia ha la licenza MIT dell'add-on dell'autore (Copyright (c) 2020 NetDaemon). Il testo completo è in
`LICENSE.md`, nella stessa cartella.

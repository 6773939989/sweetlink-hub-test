# NetDaemon V7 (Sweetplace)

NetDaemon permette di scrivere in C# le automazioni di Home Assistant. Questo add-on è la copia di Sweetplace
dell'add-on NetDaemon V7 (.NET 11) di net-daemon. Fa girare il Core Sweetplace, il motore di automazioni della
TUA casa, nelle sue versioni scritte per .NET 11.

La copia contiene la stessa applicazione dell'autore, versione 26.51.0, senza modifiche. Cambiano il nome, il
numero di versione, l'immagine da cui Home Assistant la scarica, che è quella di Sweetplace, e due impostazioni:
il programma da avviare e la porta 10000. Il numero di versione è la versione dell'autore più la revisione della
copia: `26.51.0.1` è la prima revisione sulla 26.51.0.

## NetDaemon V6 e V7

V6 gira su .NET 10, V7 su .NET 11, e un Core Sweetplace scritto per una delle due non gira sull'altra. Per questo
sono due add-on distinti, con due cartelle distinte: `/config/netdaemon6` e `/config/netdaemon7`.

I due add-on possono essere installati insieme, ma **il Core Sweetplace deve girare in uno solo dei due**. Se
girasse in tutti e due, le automazioni della casa partirebbero due volte. Tutti e due si avviano da soli con
l'apparecchio: quello che non deve far girare il Core va fermato e lasciato con l'avvio automatico spento.

## Dove stanno i dati

Il Core Sweetplace sta nella cartella `/config/netdaemon7`, dentro la cartella di configurazione di Home
Assistant. L'add-on la monta in lettura e scrittura. I dati non stanno nello spazio dell'add-on: l'immagine non
porta niente con sé.

## La porta 10000

Sulla porta 10000 il Core Sweetplace risponde con il configurator di Sweetplace. La copia la apre sulla stessa
porta dell'apparecchio: quando il proprietario apre l'accesso all'installatore o all'assistenza di Sweetplace,
il configurator si raggiunge da remoto attraverso quella porta. Le altre porte dell'autore restano chiuse.

## Opzioni

Le opzioni sono quelle dell'autore. Cambia solo il valore di partenza di `app_assembly`.

| Opzione | A cosa serve | Valore di partenza |
|---|---|---|
| `log_level` | il livello minimo dei messaggi nel registro: `trace`, `debug`, `information`, `warning`, `error` o `critical` | `information` |
| `app_config_folder` | la cartella del Core Sweetplace. Lasciala com'è | `/config/netdaemon7` |
| `app_assembly` | il programma da avviare dentro la cartella: il Core Sweetplace. Lascialo com'è | `SWPLHA.dll` |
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

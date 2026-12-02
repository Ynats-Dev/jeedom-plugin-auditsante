---
layout: default
lang: it_IT
---

# Changelog Audit Santé

# 26/11/2026 - 0.1.1

- Controlli più precisi, senza doppi conteggi: i dispositivi di un plugin disattivato o rimosso non sono più ripetuti negli altri controlli (silenziosi, in timeout, senza oggetto, valori anomali...), e uno scenario attivato da uno di essi viene segnalato; escludere un plugin disattivato lo esclude anche dai «Dispositivi fantasma», la cui eliminazione automatica rispetta le esclusioni; un oggetto che mostra uno scenario non è più vuoto; uno scenario in errore ma disattivato passa a «da verificare»; uno scenario che non può più avviarsi non è più contato anche in «Scenari che non si avviano più»; i dispositivi e gli scenari disattivati non sono più ripetuti in «senza comandi» e «vuoti»; la previsione delle batterie parte dal livello attuale e ignora le rilevazioni più vecchie di due settimane; il volume della cronologia classifica i comandi sul totale delle due tabelle.
- Rapporto di diagnostica: nuove sezioni «Controlli ignorati» (date, autore e motivo) e «Elementi esclusi dai controlli»; gli elementi esclusi compaiono anche sotto ogni controllo.
- Monitoraggio nel tempo: etichetta «Nuovo» sugli elementi comparsi dall'audit precedente, filtro «Nuovi» e promemoria nell'intestazione; curva del punteggio sugli ultimi 30 audit; pulsante «Analisi d'impatto» che elenca tutto ciò che usa un dispositivo, un comando o uno scenario prima di eliminarlo. Nuovo controllo «Errori ripetuti nei log» (errori raggruppati per messaggio nelle ultime 24 ore).
- Otto nuovi controlli. Scenari: possibili cicli tra scenari (avvio, variabile o comando che ne attiva un altro), programmazioni che non scattano mai (non valide, impossibili o datate in un anno passato), attivatori su un comando azione, scenari in corso da più di un'ora. Dispositivi e comandi: sensori bloccati (valore ricevuto ma invariato, ritardo regolabile), valori anomali (fuori limiti o sonda DS18B20 guasta), dispositivi duplicati (stesso identificativo di apparecchio) e previsione delle batterie presto scariche in base al loro storico.
- Pulsante «Escludi» su altri controlli: widget personalizzati inutilizzati, scenari vuoti, scenari programmati ogni minuto, dispositivi senza comandi o visibili senza oggetto padre, plugin attivi senza dispositivi (widget tenuto di riserva, regolazione che deve girare ogni minuto, dispositivo contenitore, plugin gateway...).
- Riferimenti non trovati: un numero attaccato a del testo o che inizia con zero (identificativo hardware come `0B11002F#ID#03020#slider#00` nei comandi di un variatore) non viene più scambiato per un comando eliminato.
- Pulsante «Escludi» esteso ai plugin disattivati, ai dispositivi muti, orfani o in timeout, agli oggetti vuoti e alle viste e ai design vuoti (sensore che cambia raramente, dispositivo stagionale, dispositivo letto dall'API, stanza preparata in anticipo...).
- Scenari e dispositivi disattivati volutamente: pulsante «Escludi» su sei controlli (scenari che non possono mai avviarsi, che non si avviano più, che usano elementi disattivati, attivati da un dispositivo disattivato, scenari disattivati dimenticati, dispositivi disattivati). L'elemento resta elencato a parte, non conta più nel punteggio e si reintegra con un clic.
- Dispositivi e comandi collegati a elementi eliminati: posizione del riferimento (azione prima o dopo l'esecuzione, azione su valore, valore collegato...), apertura diretta della configurazione avanzata del comando e pulsante che rimuove l'azione orfana tramite Jeedom.
- Comando informazione: un'azione prima o dopo l'esecuzione, che Jeedom non mostra su questo tipo di comando, viene segnalata come nascosta, con la procedura (salvare il comando senza modificare nulla, o il pulsante «Elimina il valore info orfano»).
- Dispositivi fantasma: correzione automatica che elimina i dispositivi dei plugin non più installati, con i loro comandi e la loro cronologia. Quelli dei plugin disattivati non vengono toccati.
- Scenari che usano elementi eliminati: ogni riferimento indica la sua posizione (trigger, condizione o azione di un blocco, e «nelle sue opzioni» se si trova in un campo dell'azione).
- I trigger di uno scenario in modalità Programmato, che Jeedom conserva nel database ma nasconde e non usa, non vengono più controllati.
- Un numero maggiore dell'ultimo identificativo assegnato da Jeedom (ID di conversazione Telegram, numero di telefono...) non viene più segnalato come riferimento non trovato.
- Resti di plugin: vengono mostrati i nomi dei parametri e spiegate le configurazioni salvate con un percorso di file o senza nome di plugin («false», «null»).

# 24/11/2026 - 0.1.0

- Prima versione: 42 controlli in 7 categorie (riferimenti interrotti, scenari, dispositivi, comandi e cronologia, oggetti/viste/design, plugin e attività, database e file).
- Indice «chi usa cosa» creato con una sola lettura del database.
- Link alla pagina Jeedom di ogni elemento segnalato.
- Archivio dei nomi: rilevazione oraria del nome di ogni elemento, lettura unica dei backup (e di cartelle aggiuntive) per le eliminazioni più vecchie, periodo di eliminazione. Lettura in background con avanzamento, avviata all'installazione, prima del primo audit (che viene avviato dall'utente).
- Correzioni automatiche limitate agli elementi che nulla può più usare.
- Dati del plugin in file JSON (`data/`), indipendenti dal database di Jeedom.
- Punteggio, lettera, controlli ignorati per una durata, commenti, rapporto di diagnostica, dispositivo utilizzabile negli scenari.
- Interfaccia e documentazione illustrata in francese, inglese, tedesco, spagnolo e italiano.
- Invio di un backup dal computer (.tar.gz, .tgz, .tar o .zip), senza dare accesso a una cartella.

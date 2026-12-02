---
layout: default
lang: de_DE
---

# Changelog Audit Santé

# 26/11/2026 - 0.1.1

- Genauere Prüfungen ohne Doppelzählung: Geräte eines deaktivierten oder entfernten Plugins werden in den anderen Prüfungen (stumm, Timeout, ohne Objekt, abweichende Werte...) nicht mehr wiederholt, und ein von ihnen ausgelöstes Szenario wird gemeldet; das Ausschließen eines deaktivierten Plugins schließt es auch von den „Geistergeräten“ aus, deren automatische Löschung Ausschlüsse beachtet; ein Objekt, das ein Szenario anzeigt, gilt nicht mehr als leer; ein fehlerhaftes, aber deaktiviertes Szenario wird zu „zu prüfen“; ein Szenario, das nicht mehr starten kann, wird nicht zusätzlich unter „Szenarien, die nicht mehr starten“ gezählt; deaktivierte Geräte und Szenarien werden unter „ohne Befehl“ und „leer“ nicht mehr wiederholt; die Batterieprognose geht vom aktuellen Stand aus und ignoriert Messwerte, die älter als zwei Wochen sind; der Verlaufsumfang ordnet die Befehle nach der Summe beider Tabellen.
- Diagnosebericht: neue Abschnitte „Ignorierte Prüfungen“ (Daten, Urheber und Grund) und „Von Prüfungen ausgeschlossene Elemente“; ausgeschlossene Elemente erscheinen auch unter jeder Prüfung.
- Verfolgung über die Zeit: Markierung „Neu“ für seit dem vorherigen Audit aufgetretene Elemente, Filter „Neu“ und Hinweis in der Kopfzeile; Kurve der Bewertung über die letzten 30 Audits; Schaltfläche „Auswirkungsanalyse“, die alles auflistet, was ein Gerät, einen Befehl oder ein Szenario verwendet, bevor man es löscht. Neue Prüfung „Wiederholte Fehler in den Logs“ (Fehler der letzten 24 Stunden, nach Meldung gruppiert).
- Acht neue Prüfungen. Szenarien: mögliche Schleifen zwischen Szenarien (Start, Variable oder Befehl, der ein anderes auslöst), nie auslösende Zeitpläne (ungültig, unmöglich oder mit vergangenem Jahr), Auslöser auf einem Aktionsbefehl, seit mehr als einer Stunde laufende Szenarien. Geräte und Befehle: eingefrorene Sensoren (Wert empfangen, aber unverändert, einstellbare Frist), unplausible Werte (außerhalb der Grenzen oder defekter DS18B20-Fühler), doppelte Geräte (gleiche Gerätekennung) und Vorhersage bald leerer Batterien anhand ihres Verlaufs.
- Schaltfläche „Ausschließen“ bei weiteren Prüfungen: ungenutzte benutzerdefinierte Widgets, leere Szenarien, minütlich geplante Szenarien, Geräte ohne Befehl oder sichtbar ohne übergeordnetes Objekt, aktive Plugins ohne Geräte (Widget in Reserve, Regelung, die jede Minute laufen muss, Container-Gerät, Gateway-Plugin...).
- Nicht gefundene Verweise: Eine Zahl, die direkt an Text grenzt oder mit einer Null beginnt (Hardwarekennung wie `0B11002F#ID#03020#slider#00` in den Befehlen eines Dimmers), wird nicht mehr für einen gelöschten Befehl gehalten.
- Schaltfläche „Ausschließen“ erweitert auf deaktivierte Plugins, stumme, verwaiste oder im Timeout befindliche Geräte, leere Objekte sowie leere Ansichten und Designs (selten wechselnder Sensor, saisonales Gerät, von der API gelesenes Gerät, im Voraus angelegter Raum...).
- Absichtlich deaktivierte Szenarien und Geräte: Schaltfläche „Ausschließen“ bei sechs Prüfungen (Szenarien, die nie starten können, nicht mehr starten, deaktivierte Elemente verwenden, von einem deaktivierten Gerät ausgelöst werden, vergessene deaktivierte Szenarien, deaktivierte Geräte). Das Element bleibt separat aufgeführt, zählt nicht mehr in der Bewertung und lässt sich mit einem Klick wieder aufnehmen.
- Geräte und Befehle, die mit gelöschten Elementen verknüpft sind: Stelle der Referenz (Aktion vor oder nach der Ausführung, Aktion bei Wert, verknüpfter Wert...), direktes Öffnen der erweiterten Befehlskonfiguration und eine Schaltfläche, die die verwaiste Aktion über Jeedom entfernt.
- Info-Befehl: Eine Aktion vor oder nach der Ausführung, die Jeedom bei diesem Befehlstyp nicht anzeigt, wird als ausgeblendet gemeldet, mit dem Vorgehen (Befehl ohne Änderung speichern oder Schaltfläche „Verwaisten Info-Wert löschen“).
- Geistergeräte: automatische Korrektur, die die Geräte nicht mehr installierter Plugins samt Befehlen und Verlauf löscht. Geräte deaktivierter Plugins bleiben unberührt.
- Szenarien, die gelöschte Elemente verwenden: Jeder Verweis zeigt seine Stelle an (Auslöser, Bedingung oder Aktion eines Blocks, und „in ihren Optionen“, wenn er in einem Feld der Aktion steht).
- Auslöser eines Szenarios im Modus Programmiert, die Jeedom in der Datenbank behält, aber ausblendet und nicht verwendet, werden nicht mehr geprüft.
- Eine Nummer, die größer ist als die letzte von Jeedom vergebene Kennung (Telegram-Chat-ID, Telefonnummer...), wird nicht mehr als nicht gefundener Verweis gemeldet.
- Plugin-Reste: Die Namen der Parameter werden angezeigt, und Konfigurationen unter einem Dateipfad oder ohne Plugin-Namen („false“, „null“) werden erklärt.

# 24/11/2026 - 0.1.0

- Erste Version: 42 Prüfungen in 7 Kategorien (defekte Verweise, Szenarien, Geräte, Befehle und Verlauf, Objekte/Ansichten/Designs, Plugins und Aufgaben, Datenbank und Dateien).
- Index „Wer verwendet was“, in einem einzigen Lesevorgang der Datenbank erstellt.
- Links zur Jeedom-Seite jedes gemeldeten Elements.
- Namensarchiv: stündliche Erfassung des Namens jedes Elements, einmaliges Lesen der Sicherungen (und zusätzlicher Ordner) für ältere Löschungen, Löschzeitraum. Lesen im Hintergrund mit Fortschrittsanzeige, gestartet bei der Installation, vor dem ersten Audit (das der Benutzer selbst startet).
- Automatische Korrekturen nur für Elemente, die nichts mehr verwenden kann.
- Plugin-Daten in JSON-Dateien (`data/`), unabhängig von der Jeedom-Datenbank.
- Bewertung, Note, für eine bestimmte Dauer ignorierte Prüfungen, Kommentare, Diagnosebericht, in Szenarien nutzbares Gerät.
- Oberfläche und bebilderte Dokumentation auf Französisch, Englisch, Deutsch, Spanisch und Italienisch.
- Hochladen einer Sicherung vom Computer (.tar.gz, .tgz, .tar oder .zip), ohne Zugriff auf einen Ordner zu geben.

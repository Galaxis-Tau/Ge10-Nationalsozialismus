# Nationalsozialismus und Zweiter Weltkrieg · Klasse 10

Interaktive Lernumgebung für Geschichte (Realschule NRW). Statische Seite ohne Build-Schritt, bereit für Netlify.

## Aufbau
- `index.html` – die gesamte Lernumgebung (Version 2.16)
- `img/` – Porträts und Plakate für die Akten (Stationen 4 bis 11)
- `netlify.toml` – Netlify veröffentlicht den Hauptordner direkt

## Auf Netlify veröffentlichen
Repository in Netlify verbinden („Add new site → Import an existing project“). Build-Befehl leer lassen, Veröffentlichungsordner `.` – das steht schon in `netlify.toml`.



## Neu in 2.16 · Datenschutz und Lizenz
- Unten auf jeder Seite ein kleiner Button „Datenschutz · Lizenz“. Er öffnet einen Hinweis nach Art. 13 DSGVO: Verantwortlich ist die Marie-Reinders-Realschule (Schulleitung Jörg Skubinn), redaktionell verantwortlich Arne Langner; keine Cookies, kein Tracking, Lernstand nur im Browser (localStorage); Hosting bei Netlify (EU-US Data Privacy Framework, Auftragsverarbeitung); Betroffenenrechte und Beschwerde bei der LDI NRW.
- Lizenz: eigene Texte, Aufgaben und Gestaltung unter CC BY-SA 4.0; Fremdmaterial und Quellenzitate ausgenommen.

## Neu in 2.15 · Stationssymbole
- Die Emojis der Stationen 1–11 sind durch KI-generierte Piktogramme ersetzt (Ordner `Stationssymbole 1 bis 11`): `img/icon-01.png` bis `img/icon-11.png`, freigestellt, 192 × 192 px. Sie erscheinen auf der Lernlandkarte, im Stationskopf und im Laufzettel. Fehlt eine Datei, zeigt die Seite wieder das Emoji.
- Das Glossar behält sein Emoji.

## Neu in 2.14 · Gestaltung „Archiv“
- Lernlandkarte und Stationsköpfe einheitlich papierweiß; Stationsnummer und Leitfrage-Hinweis in gedecktem Rot, Titel in Graphit. Die Brauntöne und die Sonderfarbe von Station 6 entfallen.
- Jede Station hat oben ein eigenes Motivband (Graphit): 1 Paragrafen · 2 Schallwellen · 3 Marschreihe · 4 Zahnrad · 5 zerbrochenes Glas · 6 Stacheldraht · 7 Blitz-Frontlinie · 8 Front mit Schnee · 9 Schreibmaschinenzeile · 10 zerstörte Stadtsilhouette · 11 Stolpersteine · Glossar Punktlinie. Definiert in `MOTIF` / `MOTIF_P` in `index.html`.
- Die Piktogramme (bisher Emojis) werden ersetzt, sobald die Grafiken vorliegen.

## Neu in 2.13 · Übersicht ohne Vermerke
- Die Kacheln der Lernlandkarte zeigen keinen „Pflicht“-Vermerk und keinen „Neu“-Stempel mehr; damit entfällt auch der beige Hintergrund der „neuen“ Stationen.

## Neu in 2.12 · Station 9 mit Tagebucheinträgen, Bilder für Station 10 und 11
- Station 9: Die sechs Personenakten enthalten statt des Berichts einen Tagebucheintrag aus der Sicht der Person und darunter die „Einordnung · Was wirklich geschah“. Texte aus `9. Widerstand/Revisionsstunde/01 Texte Tagebuecher_Widerstand.docx` (zwei Tippfehler korrigiert).
- Keine Vorab-Zusammenfassung mehr (Motiv · Form · Möglichkeiten · Stufe): Nach dem Steckbrief beginnt direkt das Tagebuch. Der Steckbrief zeigt zusätzlich die Stellung; bei der Rosenstraße „Im Tagebuch spricht: eine unbekannte Frau“.
- Lesehilfen: Zwischenüberschriften je Absatz, hervorgehobene Schlüsselstellen und Worterklärungen. In Fassung A immer sichtbar, in Fassung B und C über den Schalter „Lesehilfen“ zuschaltbar (Einstellung wird je Fassung gespeichert).
- Neu berechnet: Markierungsschlüssel (Fassung B), Lückentexte (Fassung A), Musterlösungen; Quizantworten an die Tagebücher angepasst. Die Worterklärungen der Tagebücher sind ins Glossar übernommen.
- Station 10 und 11: Die sechs Symbolbilder aus `10 und 11. Symbolbilder` sind als `img/s10-…jpg` und `img/s11-…jpg` (800 × 800 px) eingebunden.

## Neu in 2.11 · Stationen 10 und 11 als Sachakten (Platzhalter ersetzt)
Beide Stationen nutzen die Aktenansicht von Station 8: Fassungen A/B/C, Lesestrategie mit Prüfen-Funktion, Lückentexte, Musterlösung, Quiz mit Lösungswort je Akte und je Akte ein fiktives Tagebuch (M4). Die Arbeitsaufträge stehen nur auf den Arbeitsblättern (`1. Eigene Stunde/10. Bombenkrieg`, `1. Eigene Stunde/11. Erinnerungskultur`).

### Station 10 · Bombenkrieg 1940 – 1945
- Leitfrage: Wer bombardierte wen – mit welchem Ziel und mit welchen Folgen für die Menschen?
- Sachakten: 01 Der Blitz (Rotterdam, London, Coventry; Tagebuch: Mädchen in Coventry) · 02 Die Antwort (moral bombing, Harris, Hamburg 1943, Dresden und falsche Opferzahlen; Tagebuch: britischer Bordschütze) · 03 Die Heimatfront (Dortmund, Hoesch/Phoenix-Hütte, Bunker, Luftwaffenhelfer, Zwangsarbeiter, „Lebenszeichen“; Tagebuch: Luftwaffenhelfer bei Hörde). Lösungswörter COVENTRY, GOMORRHA, BUNKER.
- Karten und Markierfarben: Blau Ziel · Rot Zerstörung · Grün Wirkung.
- Aktenbilder (noch zu erzeugen, Prompts in `10 und 11. Symbolbilder/Generierungsprompts.json`): `img/s10-coventry-maedchen.jpg`, `img/s10-lancaster-bordschuetze.jpg`, `img/s10-luftwaffenhelfer-dortmund.jpg`. Bildplätze M3 für historische Fotos: `img/s10-m3-coventry.jpg`, `img/s10-m3-hamburg.jpg`, `img/s10-m3-dortmund.jpg` (werden nur angezeigt, wenn vorhanden).

### Station 11 · Erinnerungskultur: Der 8. Mai 1945
- Leitfrage: Der 8. Mai 1945 – Niederlage oder Befreiung? Für wen, und wie erinnern wir heute daran?
- Sachakten: 01 Der Soldat (Kapitulation, Gefangenschaft, Legende von der „sauberen Wehrmacht“, Helmut Schmidt, Wehrmachtsausstellung) · 02 Die Zwangsarbeiterin (Zwangsarbeit in Dortmund, Gestapo-Morde Bittermark/Rombergpark, Displaced Persons, Stiftung EVZ, Karfreitagsgedenken) · 03 Die Familie (Trümmer, Besatzung, Heinemann 1970, Weizsäcker 1985, DDR-Feiertag, Berlin 2020/2025, Stolpersteine, Steinwache). Lösungswörter NIEDERLAGE, BEFREIUNG, RUINEN.
- Karten und Markierfarben: Blau Erleben · Rot Deutung · Grün Erinnerung.
- Aktenbilder: `img/s11-soldat-kapitulation.jpg`, `img/s11-zwangsarbeiterin.jpg`, `img/s11-familie-dortmund.jpg`; Bildplätze M3: `img/s11-m3-karlshorst.jpg`, `img/s11-m3-bittermark.jpg`, `img/s11-m3-truemmer.jpg`.
- Kleine Korrektur für alle Sachakten-Stationen: Der Hilfetext in Fassung B nennt jetzt „drei“ statt „vier“ Farben, wenn die Station drei Farben hat.

### Quellen Stationen 10 und 11
Overy, Der Bombenkrieg (2014) · ZMSBw/bpb, Grafik „Bombenkrieg 1940–1945“ · Coventry City Council · Universität Hamburg (Operation Gomorrha) · GHDI (Bericht des Hamburger Polizeipräsidenten) · Dresdner Historikerkommission, Abschlussbericht 2010 · Stadtarchiv Dortmund (Zeitzeichen „Lebenszeichen“; Gedenken in der Bittermark) · Overmans, Deutsche militärische Verluste (1999) · bpb (Wehrmachtsausstellung; Befreiung vom Nationalsozialismus; Stiftung EVZ) · BMF-Monatsbericht 11/2025 · berlin.de · Weizsäcker, Rede vom 8. Mai 1985.


## Neu in 2.10 · Station 8: Tagebücher als Perspektivtexte
- Jede Sachakte von Station 8 hat ein neues Material M4: ein fiktives Tagebuch (deutscher Soldat, Oktober 1941 · sowjetischer Kriegsgefangener im Stalag 326, Dezember 1941 · Mädchen in Leningrad, Januar 1942). Inhalt nur aus Bericht und Quellen der jeweiligen Akte.
- Neuer Materialtyp `tagebuch`: liniertes Blatt, Hinweis „Fiktiver Text · keine historische Quelle“, Worterklärungen.
- Bewusst kein Text in Tanja Sawitschewas Namen: Ihr echtes Notizbuch bleibt Quelle M2.
- Einleitung, Hilfen (Satzbausteine, Tipp) und Urteilskriterien von Station 8 auf die Tagebücher abgestimmt. Arbeitsblatt: Karten mit ein bis drei Schlagworten aus der Sicht der Person.

## Neu in 2.9 · Symbolbilder für die Stationen 7 und 8
- Sechs KI-generierte Symbolbilder als Aktenbilder eingebaut (800 × 800 px, JPG): `s7-angreifer`, `s7-wielun`, `s7-exodus`, `s8-befehle`, `s8-stalag`, `s8-leningrad`. Quelle: Ordner „7 und 8. Symbolbilder“ (mit Generierungsprompts).
- Bildunterschrift in allen sechs Akten: „Symbolische KI-Illustration; keine historische Aufnahme.“ – wie bei Station 6. Alt-Text entsprechend.
- Die Bildplätze M3 für historische Fotos bleiben frei und heißen jetzt `img/s7-panzer.jpg`, `img/s7-m3-wielun.jpg`, `img/s7-m3-exodus.jpg`, damit die Symbolbilder nicht als historisches Material erscheinen.

## Neu in 2.8 · Station 9 Widerstand: Berichte neu geschrieben
- Alle sechs Personenakten neu formuliert: Im Zentrum stehen die Ereignisse und das Motiv. Kurze Hauptsätze, wenige Nebensätze, abwechslungsreiche Satzanfänge.
- Motiv und Form sind wie in der Lösung des Sicherungsbogens zugespitzt und stehen am Anfang, mitten im Text („Zugespitzt …“) und am Ende:
  01 Scholl: Krieg und Staatsform · Flugblätter · Widerstand
  02 Stauffenberg: Krieg · Attentat · Widerstand
  03 Galen: Formen des Holocaust · öffentliche Predigt · Protest
  04 Bonhoeffer: Formen des Holocaust und Staatsform · Predigt, später geheimer Widerstand · Protest, später Widerstand
  05 Rosenstraße: Formen des Holocaust · Protest auf der Straße · Protest
  06 Herrmann: Krieg und Staatsform · Flugblätter und Berichte · Widerstand
- Neu berechnet: Markierungsschlüssel (Fassung B), Fassung A, Wortlisten, Lückentexte, Musterlösungen und die Motivfrage im Quiz.

## Station 9 · Widerstand gegen den Nationalsozialismus (bis 2.4 Station 8)
- Sechs Personenakten als Karteikasten: Scholl, Stauffenberg, Galen, Bonhoeffer, Frauen der Rosenstraße, Lilo Herrmann.
- Je Akte drei Fassungen: **A** stark unterstützt (Bericht mit Zwischenüberschriften, Wortliste, Lückentexte Motiv · Form · Möglichkeiten), **B** Originalbericht mit Lesestrategie „farbig markieren“ samt Prüfen-Funktion, Begriffen, Satzbausteinen und Konnektoren, **C** Originalbericht mit Absatznummern und Schreibplan. Musterlösung in allen Fassungen.
- Quiz zum Leseverstehen mit Lösungswort je Akte, Glossar mit Fundstelle.

## Station 6 · Verfolgung und Holocaust (neu in 2.3)
- Vier Opferakten mit Stacheldraht-Gestaltung, Aktenreiter in den Kartenfarben:
  01 Hans Frankenthal (Juden, **Mint**) · 02 Johann „Rukeli“ Trollmann (Sinti und Roma, **Blau**) · 03 Rudolf Brazda (Homosexuelle, **Beige**) · 04 Sinaida Baschlai (Zwangsarbeiter, **Lachs**).
- Je Akte drei Fassungen nach Leisen (A/B/C) mit Lückentexten, Lesestrategie in vier Farben und Schreibplan.
- Die Arbeitsaufträge stehen nur auf dem Arbeitsblatt (Papier). Reiterfolge: Opferakten · Quiz · Sicherung · Glossar.
- Reiter „Sicherung“: Opferstatistik (M1), Mordmittel und Vernichtungslager (M2), Auszug aus dem Protokoll der Wannsee-Konferenz (M3), Merksatz.
- Porträts `img/h1-…` bis `img/h4-…`: symbolische KI-Illustrationen, keine historischen Porträts (Hinweis steht unter jedem Bild).

## Quellen Station 6
USHMM Holocaust-Enzyklopädie · bpb · Stiftung EVZ · DHM LeMO · Gedenkstätten Buchenwald und Neuengamme · Arolsen Archives · Villa ten Hompel Münster · GHDI (Wannsee-Protokoll).

## Neu in 2.4 · Stationen 4 und 5 als Sachakten
Beide Stationen nutzen dieselbe Aktenansicht wie Station 6 und 8 (Fassungen A/B/C, Lesestrategie mit Prüfen-Funktion, Lückentexte, Musterlösung, Quiz mit Lösungswort je Akte). Neu ist ein Aktendeckblatt statt der Personalien und ein Bereich **Material** unter dem Bericht (Tabellen, Plakate, Quellen). Die Arbeitsaufträge stehen nur auf den Arbeitsblättern (`1. Eigene Stunde/Wirtschaft`, `1. Eigene Stunde/Judenverfolgung`).

### Station 4 · Aufrüstung und Wirtschaft
- Sachakten: 01 Industrie und Aufrüstung (LW RÜSTUNG) · 02 Mythos Autobahnbau (MYTHOS) · 03 Reichsarbeitsdienst (SPATEN).
- Markierfarben: Rot Propaganda · Blau Maßnahmen · Gelb Ziel · Grün Wirklichkeit.
- Material: Arbeitslose 1933–1938; Beschäftigte nach Branchen (Mason); Rüstungsausgaben und Volkseinkommen; Plakate.
- Bilder: `img/s4-plakat-24-milliarden.jpg` (NSDAP-Plakat 1936, Urheber unbekannt, gemeinfrei), `img/s4-plakat-rad.jpg` (RAD-Werbeplakat 1938, **Herkunft noch klären**), `img/s4-plakat-reichsautobahn.jpg` (Robert Zinner, um 1936, DHM – **urheberrechtlich geschützt, nicht hochgeladen**; die Seite blendet das Bild aus, solange die Datei fehlt).

### Station 5 · Judenverfolgung 1933 – 1939
- Sachakten nach Zeitabschnitten: 01 1933 – Ausgrenzung (BOYKOTT) · 02 1935 – Entrechtung (GESETZ) · 03 1938/39 – Gewalt und Beraubung (FALLE), mit Dortmunder Bezügen (Polenaktion, Synagoge Hiltropwall, Hörde).
- Markierfarben: Rot Feindbild · Blau Maßnahmen · Gelb Ziel · Grün Auswirkungen.
- Material: Zeitleisten, Schildaufschrift beim Boykott, Auszüge aus den Nürnberger Gesetzen (RGBl. 1935 I, S. 1146 f., Wortlaut unverändert, mit Worterklärungen), Pogrom in Zahlen.
- Optionale Bilder (werden nur angezeigt, wenn die Datei vorhanden ist): `img/s5-boykott.jpg` (Bundesarchiv Bild 102-14468, Georg Pahl, CC BY-SA 3.0 DE – Namensnennung steht in der Akte), `img/s5-nuernberg.jpg`, `img/s5-synagoge.jpg`.

### Quellen Stationen 4 und 5
Statistisches Jahrbuch für das Deutsche Reich 1937, 1939/40 · bpb („Wirtschaft und Gesellschaft unterm Hakenkreuz“; Dossier Antisemitismus/Novemberpogrom) · DHM LeMO (Reichsautobahnen, Reichsarbeitsdienst, Nürnberger Gesetze) · GHDI (Reichsautobahnen) · schule-bw (Autobahn) · T. W. Mason, Arbeiterklasse und Volksgemeinschaft (1975), nach A. Tooze, Ökonomie der Zerstörung (2007) · USHMM (Novemberpogrom, Polenaktion) · Gedenkstätte Steinwache Dortmund · Schulbuchvorlage „Nationalsozialistische Wirtschaftspolitik“ (M3; Originalquelle noch ergänzen).

## Neu in 2.5 · Neue Stationsfolge, Stationen 7 und 8, Platzhalter 10 und 11
Reihenfolge: 1 Machtübernahme · 2 Führerkult · 3 Jugend · 4 Aufrüstung und Wirtschaft · 5 Judenverfolgung · 6 Holocaust · **7 Blitzkrieg (neu)** · **8 Vernichtungskrieg (neu)** · 9 Widerstand · 10 Bombenkrieg (Platzhalter) · 11 Erinnerungskultur (Platzhalter) · Glossar. Die frühere Station „Außenpolitik & Bündnispolitik“ ist entfallen; der Hitler-Stalin-Pakt steht jetzt in Station 7.

### Station 7 · Blitzkrieg 1939/40
- Leitfrage: Was machte den deutschen Blitzkrieg so schnell – und wie wirkte er?
- Sachakten: 01 Die Angreifer (deutsche Soldaten) · 02 Die Opfer (Polen 1939) · 03 Die Besiegten (Frankreich 1940). Lösungswörter PANZER, WIELUN, EXODUS.
- Karten und Markierfarben: Blau Tempo · Rot Überwältigung · Grün Wirkung.
- Material: Zeitleiste Westfeldzug, Böll-Brief (Pervitin), Hitler-Rede 1.9.1939, Zahlen zu Wieluń und Frankreich, Marc Bloch (gemeinfrei, eigene Übersetzung). Bildplätze: `img/s7-panzer.jpg`, `img/s7-wielun.jpg`, `img/s7-exodus.jpg` (werden nur angezeigt, wenn vorhanden).

### Station 8 · Vernichtungskrieg 1941/42
- Leitfrage: Wen traf der deutsche Vernichtungskrieg – warum und mit welcher Wirkung?
- Sachakten: 01 Die Befehle (Täter) · 02 Die Kriegsgefangenen (Opfer, Stalag 326 Senne) · 03 Die Blockade Leningrads (Opfer). Lösungswörter BEFEHL, SENNE, HUNGER.
- Karten und Markierfarben: Blau Opfer · Rot Feindbild · Grün Wirkung.
- Quellen: Halder-KTB 30.3.1941, Richtlinien 19.5.1941, Reichenau-Befehl 10.10.1941, OKW-Anordnung 8.9.1941, Seekriegsleitung 29.9.1941, Tagebuch Tanja Sawitschewa (eigene Übersetzung). Bildplätze: `img/s8-stalag.jpg`, `img/s8-leningrad.jpg`, `img/s8-befehle.jpg`.

### Quellen Stationen 7 und 8
Frieser, Blitzkrieg-Legende (1995) · Böhler, Auftakt zum Vernichtungskrieg (2006) · Bloch, L’Étrange Défaite · Böll, Briefe aus dem Krieg · Ohler, Der totale Rausch · Scheck, Hitlers afrikanische Opfer · Streit, Keine Kameraden · Ganzenmüller, Das belagerte Leningrad · GHDI · bpb · Gedenkstätte Stalag 326 · IPN/dzieje.pl (Wieluń).

## Neu in 2.6 · Kartenfarben Station 9 (Widerstand)
- Jede Personenakte hat eine feste Kartenfarbe; das Porträt bekommt einen Rand in dieser Farbe (Aktenübersicht, Akte, Quiz), der Reiter zeigt die Farbe als Wort, die Personalien zeigen ein Farbfeld.
- 01 Sophie Scholl **Hellblau** (#8ec5ea) · 02 Claus von Stauffenberg **Mintgrün** (#9fe0b0) · 03 Clemens August von Galen **Grün** (#3f9c4a) · 04 Dietrich Bonhoeffer **Gelb** (#f2d04a) · 05 Frauen der Rosenstraße **Rosa** (#f4a7c3) · 06 Lilo Herrmann **Rot** (#d9393b).
- Dieselben Farben haben die Porträtrahmen in der Präsentation „Akte Widerstand“ (Folien 2, 7, 9).
- Technisch: `W_FARBEN` und `rand:true` im Set `AKSETS.widerstand`, CSS-Klasse `.lichtbild.pc`.

## Neu in 2.7 · Kern der Akten in Station 9 (Widerstand)
- Jede Personenakte beginnt mit „Auf einen Blick“ und endet mit „Zusammengefasst“: Kernmotiv, Kernmöglichkeit und Kernform aus den Teilzielen der Revisionsstunde sind fett hervorgehoben. Der übrige Bericht bleibt vollständig erhalten.
- Kern je Akte: 01 Scholl – gegen den Krieg (Kriegserfahrung der Gruppe) / Schreibmaschine / Flugblätter · 02 Stauffenberg – Krieg verloren / Gewalt (Zugang zu Hitler, Sprengstoff) / Attentat · 03 Galen – Glaube / Öffentlichkeit / Predigt · 04 Bonhoeffer – Glaube / Öffentlichkeit / Predigt (später geheimer Widerstand) · 05 Rosenstraße – Liebe und Sorge um die Männer / Öffentlichkeit / Protest · 06 Herrmann – gegen Faschismus und Krieg / Schreibmaschine / Flugblätter und Berichte.
- Fassung A: eigener Abschnitt „Auf einen Blick“ vorn und „Zusammengefasst“ hinten.
- Musterlösung: jede Zeile beginnt mit „Kern: …“.
- Lesestrategie (Fassung B): Die Satznummern in `MARK_KEY` sind um die neuen Einleitungssätze verschoben; Sätze aus „Auf einen Blick“ und „Zusammengefasst“ gelten als erlaubte Markierungen.

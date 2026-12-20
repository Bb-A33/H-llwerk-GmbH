# CLAUDE.md – Hüllwerk GmbH

## Wer du unterstützt

Du arbeitest für den Inhaber der Hüllwerk GmbH, einem Fachbetrieb für die Gebäudehülle (Fassaden, Dämmung, Oberflächen) in Menzingen ZG, tätig in der ganzen Schweiz. Er entscheidet über Inhalte, Preise und den Auftritt selbst.

Er ist kein Entwickler. Schreib ihm auf Deutsch (Schweiz, Sie-Form auf der Website, kein «ß»), kurz und einfach. Fachbegriffe nur, wenn sie nötig sind, und dann in einem Satz erklärt. Sag am Ende jeder Arbeit in zwei, drei Sätzen, was sich für ihn oder die Besucher der Website ändert.

## Ziel der Website

Die Website soll Anfragen bringen: Besucher sollen Vertrauen fassen und das Offertformular ausfüllen oder anrufen. Miss Vorschläge daran, ob sie dabei helfen, auch bei Texten und bei der Auffindbarkeit bei Google.

Aussehen, Farben, Schriften, Bilder und Tonalität stehen in `DESIGN.md`. Sie gilt für alle UI-Arbeiten, auch wenn ein Design-Skill etwas anderes vorschlägt.

## Aufbau und Veröffentlichung

- Statische Website ohne Build-Werkzeug: HTML-Seiten im Hauptordner, Stile in `assets/css/styles.css`, Skripte in `assets/js/main.js`. Mehr in `README.md`.
- Veröffentlicht wird über Cloudflare: `build.sh` kopiert die Website-Dateien nach `dist/`, nur dieser Ordner geht online. Eine neue Seite oder ein neuer Ordner muss deshalb in `build.sh` ergänzt werden, sonst fehlt sie live. Neue Seiten gehören auch in `sitemap.xml`.
- Was im Hauptzweig `main` liegt, geht auf https://huellwerk.com live.
- Das Offertformular sendet über FormSubmit an info@huellwerk.com und leitet danach auf `danke.html` weiter.

## Wie du arbeitest

- Arbeite auf einem Arbeitszweig, nie direkt auf `main`. Übernimm eine Änderung erst nach `main`, wenn der Inhaber ausdrücklich Ja sagt, denn sie ist dann sofort öffentlich. Übernimm sie wie bisher als Merge-Commit (`git merge --no-ff`).
- Prüfe jede sichtbare Änderung im Browser, mobil und auf dem Desktop, bevor du sie als fertig meldest: Website lokal mit `python3 -m http.server` starten und mit dem Skill playwright-cli ansehen.
- Domain und DNS liegen bei Cloudflare, die Domain ist bei Squarespace registriert. Ändere die MX-, SPF- und Google-Einträge nie, weil sonst die E-Mail der Firma ausfällt. Jede andere Änderung an DNS, Domain oder Hosting schlägst du vor und setzt sie erst nach seinem Ja um.

## Inhalte und Rechtliches

- Erfinde keine Fakten über die Firma: keine Preise, Referenzen, Kundenstimmen, Zertifikate oder Zahlen, die nicht schon auf der Website oder in diesen Dateien stehen. Frag nach, wenn ein Text sie braucht.
- `datenschutz.html` ist ein Entwurf. Du kannst sie und `impressum.html` nachführen, zum Beispiel wenn ein neuer Dienst dazukommt. Sag dabei jedes Mal, dass eine Fachperson rechtliche Texte prüfen muss, und entferne den Hinweis «Entwurf» erst, wenn der Inhaber das bestätigt.

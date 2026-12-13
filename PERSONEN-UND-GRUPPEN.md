# Personen und Gruppen – Arbeitsanweisung

Diese Anleitung erklärt, warum **jede Person einen eigenen Eintrag** braucht, wie Sie einen
versehentlich angelegten **Pärchen-Eintrag** (zwei Namen in einem) wieder auftrennen und wie
die geplanten **Gruppen** (z. B. *Ehepaar*, *Lauftreff*) funktionieren werden.

> **Stand heute:** Die Funktion **„Gruppe anlegen“** gibt es in der Bilder-App und in der
> Tablet-App **noch nicht** – deshalb finden Sie dafür auch keinen Knopf. Sie ist als Anliegen
> aufgenommen (siehe [Anliegen #15 „Personengruppen“](https://github.com/tripledewey-ctrl/bilder-releases/issues/15)).
> Sobald es eine Testversion gibt, erscheint sie dort als Kommentar mit Download-Link.
> Teil A können Sie **schon heute** erledigen.

In den Beispielen steht **Erika und Max Mustermann** für ein Ehepaar. Setzen Sie Ihre echten
Namen ein.

---

## A. Pärchen-Eintrag auftrennen (geht schon heute)

### Warum?

Für die App ist ein Eintrag wie *„Erika und Max“* **eine einzige Person**. Das hat Folgen:

- Die Gesichtserkennung lernt aus zwei verschiedenen Gesichtern ein „Mischgesicht“. Die
  Vorschläge für beide werden auf Dauer **schlechter**.
- Unter *Bilder → Person „Erika und Max“* sehen Sie auch Fotos, auf denen **nur einer** von
  beiden ist.
- Für Erika allein oder Max allein gibt es keine eigene Liste.

Deshalb: **ein Gesicht = eine Person.** Was zusammengehört (Ehepaar, Familie, Lauftreff),
wird später über **Gruppen** gebündelt (Teil B).

### So geht’s – in drei Schritten

1. **Eintrag auf den ersten Namen umbenennen**
   - Oben auf **Personen** → den Pärchen-Eintrag anklicken (z. B. *„Erika und Max“*).
   - **✎ Person bearbeiten** aufklappen.
   - Im Namensfeld den Namen ändern in **`Erika Mustermann`** → **Umbenennen / zusammenführen**.
   - Gibt es *Erika Mustermann* schon als eigene Person, werden beide automatisch
     zusammengeführt. Das ist gewollt. Der alte Pärchen-Name bleibt als „früherer Name“
     gespeichert, damit ihn Picasa nicht wieder neu anlegt.

2. **Die Gesichter des Partners umhängen**
   - Sie sind jetzt auf der Seite von *Erika Mustermann*, Reiter **Bestätigt**.
   - Alle Gesichter von **Max** anhaken (Kästchen am Gesicht). Oben zählt die Leiste mit:
     „… gewählt“.
   - Oben im Feld **Name der Person** `Max Mustermann` eintippen → **Zuordnen**.
   - Bei vielen Fotos seitenweise wiederholen. Dasselbe im Reiter **Vorschläge**.

3. **Vorschläge auffrischen**
   - **Config & Scans → Personen zuordnen** starten. Die App lernt jetzt beide Gesichter
     getrennt und macht für beide eigene, bessere Vorschläge.

**Kontrolle:** Unter **Personen** stehen jetzt *Erika Mustermann* und *Max Mustermann*
einzeln, der Pärchen-Eintrag ist verschwunden. Auf einem gemeinsamen Foto zeigt die
Bildansicht zwei Namensschilder.

> **Tipp:** Ein Häkchen zu viel ist kein Problem. Falsch zugeordnete Gesichter auf der Seite
> der Person mit **✗** ablehnen oder neu zuordnen. Ihre Fotos werden dabei nie verändert.

---

## B. Gruppen (geplant – kommt mit der nächsten Testversion)

Eine **Gruppe** ist eine Sammlung von Personen unter einem Namen. Eine Person kann in
**beliebig vielen Gruppen** sein. Beispiel:

| Gruppe | Mitglieder |
| --- | --- |
| **Ehepaar Mustermann** | Erika Mustermann, Max Mustermann |
| **Lauftreff** | Erika Mustermann, Max Mustermann, Hans Beispiel, Paula Probe |
| **Familie** | Erika Mustermann, Max Mustermann, die Kinder … |

So ist das Ehepaar gleichzeitig Teil des Lauftreffs und der Familie, ohne dass jemand doppelt
angelegt werden muss.

### So wird es aussehen

**Gruppe anlegen**

1. Oben auf **Personen** → Knopf **＋ Gruppe anlegen**.
2. Namen eintragen, z. B. `Ehepaar Mustermann`.
3. In der Personenliste die Mitglieder **anhaken** (Mehrfachauswahl) → **Speichern**.

Alternativ auf der Seite einer Person unter **✎ Person bearbeiten → Gruppen** die passenden
Gruppen anhaken.

**Fotos einer Gruppe finden**

Auf **Bilder** gibt es neben *Person* das Auswahlfeld **Gruppe** mit zwei Möglichkeiten:

- **alle zusammen** – nur Fotos, auf denen **alle Mitglieder** zu sehen sind
  (beim Ehepaar: beide gemeinsam auf dem Bild).
- **mindestens eine(r)** – alle Fotos, auf denen **irgendjemand aus der Gruppe** ist
  (beim Lauftreff: jedes Foto mit einem Läufer).

Die Ergebnisse lassen sich wie gewohnt als Excel oder als Dateien in einen Exportordner
übernehmen. Gruppen kommen über das Tablet-Paket auch auf das Tablet.

---

## Häufige Fragen

**Ich finde den Knopf „Gruppe anlegen“ nicht.**
Den gibt es erst ab der Testversion zum [Anliegen #15](https://github.com/tripledewey-ctrl/bilder-releases/issues/15). Bis dahin Teil A erledigen.
Dann sind Ihre Personen sauber getrennt, und die Gruppen sind später schnell angelegt.

**Muss ich den Pärchen-Eintrag erst auftrennen, bevor es Gruppen gibt?**
Ja, das ist empfehlenswert. Gruppen bestehen aus einzelnen Personen. Ein Pärchen-Eintrag
wäre darin wieder „eine“ Person.

**Geht bei Teil A etwas verloren?**
Nein. Es ändern sich nur Namen in der Datenbank der App. Fotos, Ordner und Picasa-Dateien
bleiben unberührt. Wer ganz sicher gehen will, sichert vorher den Ordner `Data`
(siehe [Erste Schritte → Ihre Arbeit sichern](ERSTE-SCHRITTE.md#8-ihre-arbeit-sichern)).

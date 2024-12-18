# Handbuch EDAG Smart City Dashboard
### Zusammenfassung der wichtigsten Funktionen

![image](https://github.com/user-attachments/assets/d6de1fca-4298-4cd9-85d5-ea2ae04aade1)
### Zugang zum Dashboard und Datenanbindung
- **Einloggen**: Benutzername und Passwort eingeben; falls kein Login existiert, erst auf **"registrieren"** klicken.
- **Datenanbindung**: Im Menü **„Datenanbindung“** auswählen:
    * Neue Konfiguration erstellen oder bestehende kopieren.
    * Informationen eingeben: Name, Typ, Client ID/Secret, App User, URLs etc.
    * Zusätzliche Services können durch Plattformanbieter erweitert werden.

### Allgemeine Einstellungen
![image](https://github.com/user-attachments/assets/f2d76d5a-65c4-4f0b-a1bc-4bfa0a60ded1)

- **Impressum und Datenschutz**: URL für Impressum und Datenschutzerklärung hinterlegen und speichern.
- **CI-Design**:
    * Farbgestaltung im Menü konfigurieren: Header, Menüs, Hover-Effekte, Scrollleisten etc.
    * Anpassungen an Dashboard, Panele, Widgets und Komponenten.

### Styling Optionen
![image](https://github.com/user-attachments/assets/09202930-c47a-4ddc-90fe-9d69cd384afe)

- **Dashboard**: Hintergrundfarben und Schriftgrößen anpassen.
- **Panele**: Farben, Rahmen und Header-Schriftgrößen konfigurieren.
- **Widgets**: Anpassung von Farben, Rahmen und Schriftarten und konfiguration von...
    * **Text**: Bearbeitungsmöglichkeiten wie Fett/Kursiv, Hyperlinks, Schriftfarben.
    * **Icons mit Links**: Auswahl von Icons und Verlinkungen.
    * **Diagramme**: 
        * 180°-/360°-Charts: Min-/Max-Werte, Einheiten
        * Linien- und Balkendiagramme: Beschriftung der Achsen, Filter, Zoom, Grenzwertlinien.
        * Kuchen- und Stageable-Charts: Farbanpassung, Stufenwerte
        * Messungen: Warnungs-/Alarmlimits, Einheit, Maximalwerte.
        * Slider: Statische Schwellwerte definieren, Farben und Texte anpassen.
        * Karten:
          * Pins und geometrische Formen (z. B. Heat Maps) konfigurieren.
          * Zoom-Optionen und Legenden gestalten.
        * Wetterwarnungen: Dynamische Hinweise aus Plattform laden.
        * iFrame: Externe Webseiten einbetten.
        * Bilder: Hochladen oder URL-basierte Bilder einbinden.
- **Logos**: Header- und Sidebar-Logos hochladen.
- **Schriftarten**:
    * Auswahl gängiger Fonts wie Helvetica, Arial, Times New Roman etc.
    * Schriftfarben für Header, Menüs, Widgets usw. definieren.

### Dashboards anlegen und Widgets konfigurieren
**Neue Dashboardseite**:
- Im Menü auf „Dashboardseite“ klicken, „Neu erstellen“ wählen.
- Einstellungen: Name, Schriftfarbe, Sichtbarkeit (Rollen-basiert), Größe (Höhe/Breite).
- Mit Panelen und Widgets füllen

### Query-Konfiguration
**Datenquelle zuweisen**:
- Sensordaten über die Plattform an Widgets binden.
- Daten dynamisch visualisieren (z. B. Diagramme, Karten)

### Vorteile des Dashboards
![image](https://github.com/user-attachments/assets/1b17c22e-1440-4db7-bd25-537f8d6b4665)

1. **Benutzerfreundlichkeit**: Klare Struktur, einfache Navigation, No Code von Anfang bis Ende.
2. **Flexibilität**: Anpassbare Layouts, Farben und Inhalte entsprechend von Vorgaben oder Vorlieben.
3. **Datenintegration**: Vielfältige Widgets für Visualisierung dynamischer Daten.
4. **CI-Konformität**: Designoptionen für einheitliches Erscheinungsbild.
5. **Effizienz**: Zeitersparnis durch Kopieren bestehender Konfigurationen.
6. **Dynamik**: Echtzeit-Datenintegration und interaktive Karten.
7. **Rollenbasierte Zugriffe**: Sichtbarkeit von Elementen gezielt steuerbar.


***


## Inhaltsverzeichnis

1. [Handbuch zur Erstellung eines Smart City Dashboards](#handbuch-zur-erstellung-eines-smart-city-dashboards)
2. [Zugang zum Dashboard und erste Datenanbindung](#zugang-zum-dashboard-und-erste-datenanbindung)
3. [Einstellungen von Informationen, Impressum und Datenschutzerklärung](#einstellungen-von-informationen-impressum-und-datenschutzerklärung)
4. [Globale Einstellungen – allgemeines CI-Design](#globale-einstellungen--allgemeines-ci-design)
    - [Einstellung des allgemeinen Layouts](#einstellung-des-allgemeinen-layouts)
    - [Styling des allgemeinen Dashboards](#styling-des-allgemeinen-dashboards)
    - [Styling der allgemeinen Panele](#styling-der-allgemeinen-panele)
    - [Styling der allgemeinen Widgets](#styling-der-allgemeinen-widgets)
    - [Styling der allgemeinen Komponenten](#styling-der-allgemeinen-komponenten)
    - [Styling der allgemeinen Logos](#styling-der-allgemeinen-logos)
    - [Styling der allgemeinen Schriftarten](#styling-der-allgemeinen-schriftarten)
5. [Dashboards anlegen und konfigurieren](#dashboards-anlegen-und-konfigurieren)
    - [Neukonfiguration eines leeren Dashboards](#neukonfiguration-eines-leeren-dashboards)
    - [Erstellen von Widgets](#erstellen-von-widgets)
    - [Konfiguration von Komponenten](#konfiguration-von-komponenten)
        - [Slider konfigurieren](#slider-konfigurieren)
        - [Diagramme konfigurieren](#diagramme-konfigurieren)
        - [Karten konfigurieren](#karten-konfigurieren)
        - [iFrames konfigurieren](#iframes-konfigurieren)
        - [Bilder konfigurieren](#bilder-konfigurieren)
    - [Kopieren von Widgets](#kopieren-von-widgets)
    - [Erstellen von Dashboardseiten](#erstellen-von-dashboardseiten)
    - [Zusammenführen von Dashboardseiten in einem Menü](#zusammenführen-von-dashboardseiten-in-einem-menü)
    - [Bearbeiten bestehender Elemente](#bearbeiten-bestehender-elemente)
6. [Tipps zum barrierefreien Styling nach dem BITV NRW](#tipps-zum-barrierefreien-styling-nach-dem-bitv-nrw)
7. [Sicherheit der Daten und Schnittstellen](#sicherheit-der-daten-und-schnittstellen)
8. [Kontakt](#kontakt)

---

## Handbuch zur Erstellung eines Smart City Dashboards

Die Backoffice-Suite für Smart City Services stellt eine zentrale Anlaufstelle dar, die für die effiziente Verwaltung und Steuerung verschiedener Daten unerlässlich ist. In der Suite sind bereits die zwei führenden urbanen Datenplattformen (Hypertegrity und DKSR) vorab angebunden. Ein einfaches Projektsetup ist somit gewährleistet.


---

## Zugang zum Dashboard und erste Datenanbindung

### Einloggen
![image](https://github.com/user-attachments/assets/9dd8f487-f962-4e1d-b6cd-c48f349eabcf)

- Benutzername und Passwort eingeben und **"anmelden"** oder **"sign in"** klicken.
- Bei Bedarf auf **"registrieren"** oder **"register"** klicken.

### Datenanbindung
![image](https://github.com/user-attachments/assets/c7ee5d8d-5bf1-4edf-81c1-65cf70ad1f66)

- Im Menü oder in der Management View **„Datenanbindung“** auswählen.
![image](https://github.com/user-attachments/assets/c27ef54c-f29f-496b-9ac4-9eeca07d420a)

- Optionen:
  1. Auf **„Neue erstellen“** klicken
  2. Auf das Symbol klicken für **„kopieren“** und somit eine bestehende Konfiguration kopieren, um die anzupassen
  3. In die eigene Plattform gehen, um diese zu erweitern oder anzupassen

![image](https://github.com/user-attachments/assets/6c7062bd-af13-4331-9d60-1230174c3ddd)

- Folgende Informationen eingeben:
  - Name, Type, Client ID, Client Secret, App User, App User Password, Auth URL, Live URL, Time Series URL, Collection/ Services
  - d.	Collections / Services wird mit jeder neuen Datenservice des Plattformanbieter erweitert. Das bedeutet, dass gegebenenfalls erneut ein Service reinkopiert werden muss. Diese Information stellt der Plattformanbieter bereit.

---

## Einstellungen von Informationen, Impressum und Datenschutzerklärung
![image](https://github.com/user-attachments/assets/04c43f93-f87d-491c-8db3-e1d6cddc87af) ![image](https://github.com/user-attachments/assets/ab437eae-7582-4c2b-b649-f65ae67c6944)

- Im Menü oder in der Management View auf **„Allgemein“** klicken.
- URL für Informationen, Impressum und Datenschutzerklärung hinterlegen und speichern.

---

## Globale Einstellungen – allgemeines CI-Design

### Einstellung des allgemeinen Layouts
**Einstellung**

![image](https://github.com/user-attachments/assets/3ac3427d-d5c1-48a3-90a4-04404612628d) 

**Anzeige**

![image](https://github.com/user-attachments/assets/2b24fcf6-31db-4108-8ab0-a1eae5d3ddb3)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den ersten Tab **„Layout“** anklicken.
- Anpassbare Bereiche:
1. Header
2. Menü
3. Hover Aktive Hintergrundfarbe oder Hover-Farbe
4. Pfeilrichtung
5. Menü Hintergrundfarbe
6. Scrollleiste Farbe
7. Scrollleiste Hintergrundfarbe

### Styling des allgemeinen Dashboards

**Einstellung**

![image](https://github.com/user-attachments/assets/0ed02583-31b1-4198-8c37-d9d918fd5f25)

**Anzeige**

![image](https://github.com/user-attachments/assets/16cdd2a4-e46f-459b-af91-40997562ee0c)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Dashboard“** auswählen.
- Anpassbare Bereiche:
8. Primäre Hintergrundfarben
9. Schriftgrößen der Headline

### Styling der allgemeinen Panele

**Einstellung**

![image](https://github.com/user-attachments/assets/38eaf7dd-8a0f-4c4d-b7de-1c1da3a288bf)

**Anzeige**

![image](https://github.com/user-attachments/assets/b00f7e0b-46da-4822-b6dc-38ebfaa2efcb)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Panel“** auswählen.
- Anpassbare Bereiche:
10. Primäre Hintergrundfarben
11. Rahmenfarben und Größen
12. Schriftgrößen der Header

### Styling der allgemeinen Widgets

**Einstellung**

![image](https://github.com/user-attachments/assets/1995b811-b576-48df-b243-2de4fb8932d5)

**Anzeige**

![image](https://github.com/user-attachments/assets/8e7f5420-5381-48e1-9c5c-b1a79ed8350b)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Widget“** auswählen.
- Anpassbare Bereiche:
13. Primäre Hintergrundfarben
14. Rahmenfarben
15. Widget Border Size, Widget Border Radius, Widget Headline Fontsize, Widget Subheadline Fontsize

### Styling der allgemeinen Komponenten

![image](https://github.com/user-attachments/assets/277dc9e2-12d1-44bf-957f-f5b26c1f2d92)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **"Component"** oder **„Komponente“** auswählen.
- Komponenten wie Diagramme, Slider und Karten können individuell angepasst werden.

| Komponente: Informationen     |                          |
|-------------------------------|--------------------------|
| Subkomponente                 | Styling                  |
|-------------------------------|--------------------------|
| Text                          | ![image](https://github.com/user-attachments/assets/be47f6c6-6703-4a8a-84f3-c50344fdcf87) |
| Text mit Icon                 | ![image](https://github.com/user-attachments/assets/592d48e9-7ba0-44e4-ad21-0d6187a3f06f) |
| Komponente: Diagramme         |                          |
|-------------------------------|--------------------------|
| Subkomponente                 | Styling                  |
|-------------------------------|--------------------------|
| 180°- Chart                   | ![image](https://github.com/user-attachments/assets/fae36859-a6bc-4d3f-aef3-453042085c61) |
| 360°- Chart                   | ![image](https://github.com/user-attachments/assets/6444f4fd-036e-4cff-8e31-6dde8c8dc283) |
| Stageable - Chart                   | ![image](https://github.com/user-attachments/assets/e4cf7fc8-d82c-4db8-ad35-003bd850e6f7) |


- Änderungen können in der Vorschau überprüft werden.

### Styling der allgemeinen Logos
- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Logo“** auswählen.
- Anpassbare Bereiche:
  - Header-Logo
  - Menü- und Sidebar-Logos

### Styling der allgemeinen Schriftarten
- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Schriftarten“** auswählen.
- Anpassbare Bereiche:
  - Schriftfamilien (z. B. Helvetica, Arial, Times New Roman)
  - Schriftfarben für Header, Menü und Widgets

---

## Dashboards anlegen und konfigurieren

### Neukonfiguration eines leeren Dashboards
- Im Menü in der Management View auf **„Widgets“** klicken.
- **„Neu erstellen“** wählen und Widget konfigurieren:
  - Name des Widgets
  - Individualisierung der Schriftfarbe mit HEX- und RGB-Werten
  - Sichtbarkeit (rollenbasiert) und Größe (Höhe/Breite)

### Erstellen von Widgets
- Im Menü in der Management View auf **„Widgets“** klicken.
- Oben rechts auf **„Neu erstellen“** klicken und die folgenden Einstellungen vornehmen:
  - Name des Widgets
  - Schriftfarbe, Rahmen, Größe und Sichtbarkeit
  - Komponententyp auswählen und konfigurieren (z. B. Text, Diagramm, Karte)

### Konfiguration von Komponenten

#### Slider konfigurieren
- Tab **„Komponente“** auswählen.
- Komponente **„Slider“** hinzufügen:
  - Minimalwert und Maximalwert festlegen.
  - Einheit einstellen (z. B. % oder °C).
  - Statische Schwellwerte definieren mit zugehörigen Farben (HEX & RGB).
  - Icons und interpretative Texte zu Schwellwerten zuordnen.
  - Vorschau prüfen und speichern.

#### Diagramme konfigurieren
- Diagrammtypen:
  - **180°-/360°-Diagramme:**
    - Min-/Max-Werte und Einheit festlegen.
    - Optional: Grenzwertlinien hinzufügen.
  - **Linien-/Balkendiagramme:**
    - X-/Y-Achsenbeschriftungen einstellen.
    - Filter und Zoom aktivieren.
    - Optional: Legenden hinzufügen und Position wählen.
  - **Kuchendiagramme:**
    - Farben und Beschriftungen anpassen.
    - Stufen und Werte definieren.
  - Änderungen speichern.

#### Karten konfigurieren
- Tab **„Komponente“** auswählen.
- Komponente **„Karte“** hinzufügen:
  - Kartentypen: Pin, geometrische Formen, Heatmaps.
  - Optionen:
    - Pop-ups, Zoom- und Scrollfunktionen aktivieren.
    - Filter und Legenden hinzufügen.
  - Farben und Icons für Pins festlegen.
  - Standard-Zoom und Anfangskoordinaten (Latitude/Longitude) definieren.
  - Änderungen speichern.

#### iFrames konfigurieren
- Tab **„Komponente“** auswählen.
- Komponente **„iFrame“** hinzufügen:
  - URL der externen Webseite eintragen.
  - Aktualisierungsintervall definieren (falls erforderlich).
  - Vorschau prüfen und speichern.

#### Bilder konfigurieren
- Tab **„Komponente“** auswählen.
- Komponente **„Bild“** hinzufügen:
  - URL oder Datei-Upload.
  - Optional: Bild als Button mit Verlinkung einrichten.
  - Vorschau prüfen und speichern.

### Kopieren von Widgets
- In der Widgetliste kann für das gewünschte Widget auf das **Kopier-Symbol** geklickt werden.
- Alle Einstellungen, außer die Datenquelle, werden übernommen.

### Erstellen von Dashboardseiten
- Im Menü in der Management View auf **„Dashboardseiten“** klicken.
- Oben rechts auf **„Neu erstellen“** klicken und folgende Angaben machen:
  - Name, Schriftfarbe und URL-Zusatz
  - Sichtbarkeit (rollenbasiert)
  - Panels hinzufügen und Widgets zuordnen

### Zusammenführen von Dashboardseiten in einem Menü
- Im Menü in der Management View auf **„Menü“** klicken.
- Menüelemente können verschoben, gelöscht oder gruppiert werden.
- Gruppen können mit Farben, Icons und URLs versehen werden.

### Bearbeiten bestehender Elemente
- Nach Aktivierung des **„Bearbeiten“-Modus** können Elemente direkt angepasst werden.
- Änderungen werden automatisch gespeichert.

---

## Tipps zum barrierefreien Styling nach dem BITV NRW

Um die Anforderungen der Barrierefreiheit gemäß BITV NRW zu erfüllen, sollten folgende Punkte beachtet werden:

- **Farbschema:**
  - Sicherstellen, dass ausreichend Kontrast zwischen Text und Hintergrund besteht (z. B. mit einem Kontrast-Checker).
  - Farben für Texte und wichtige Informationen nicht allein zur Unterscheidung verwenden. Ergänzende Symbole oder Beschriftungen einfügen.

- **Schriftarten:**
  - Klare und leicht lesbare Schriftarten wie Arial oder Verdana verwenden.
  - Schriftgröße anpassbar gestalten, mindestens 12 pt als Standard.

- **Navigation:**
  - Fokusreihenfolge logisch und konsistent gestalten.
  - Tastatur-Navigation unterstützen (Tab, Enter, etc.).

- **Bilder und Medien:**
  - Alternativtexte für Bilder bereitstellen, die den Inhalt oder Zweck beschreiben.
  - Videos mit Untertiteln oder Transkriptionen ausstatten.

- **Interaktive Elemente:**
  - Buttons und Links mit ausreichend großer Klickfläche versehen.
  - Eindeutige Beschriftungen für Formulare und interaktive Elemente hinzufügen.

- **Testen:**
  - Tools wie WAVE oder Axe für Accessibility-Tests einsetzen.
  - Feedback von Nutzer:innen mit Behinderungen einholen.

---

## Sicherheit der Daten und Schnittstellen

- **Moderne REST-Schnittstellen:** Effiziente und sichere Datenübertragung zwischen Systemkomponenten.
- **Automatisierungs-Pipeline:** Inklusive Virus-Scans für höchste Sicherheit.
- **Interne APIs:** Nur für die Kommunikation zwischen Frontend und Backend zugänglich, abgesichert durch KeyCloak.
- **Datenflusskontrolle:** Über NGINX-Proxymanager zur Vermeidung unautorisierter Zugriffe.

---

## Kontakt

**Alexander Süssemilch**  
E-Mail: [alexander.suessemilch@edag.com](mailto:alexander.suessemilch@edag.com)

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

### Query-Konfiguration in Komponenten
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
        - [Tab Konfiguration](#tab-konfiguration-ausfüllen)
          - [Informationskomponente I: **Text**](#Informationskomponente-I-konfigurieren)
          - [Informationskomponente II: **Icon mit Link**](#Informationskomponente-II-konfigurieren)
          - [Diagrammkomponente I: **180° Diagramm oder 360° Diagramm**](#Diagrammkomponente-I-konfigurieren)
          - [Diagrammkomponente II: **Stageable Chart**](#Diagrammkomponente-II-konfigurieren)
          - [Diagrammkomponente III: **Pie Chart**](#Diagrammkomponente-III-konfigurieren)
          - [Diagrammkomponente IV: **Line Chart und Bar Chart**](#Diagrammkomponente-IV-konfigurieren)
          - [Diagrammkomponente V: **Messungen**](#Diagrammkomponente-V-konfigurieren)
          - [Sliderkomponente I: **farbiger Slider**](#Sliderkomponente-I-konfigurieren)
          - [Sliderkomponente II: **Slider Übersicht**](#Sliderkomponente-II-konfigurieren)
          - [**Kartenkomponente**](#Kartenkomponente-konfigurieren)
          - [**Wetterwarnungen**](#Wetterwarnungen-konfigurieren)
          - [**Kombinierte Komponenten**](#Kombinierte-Komponenten-konfigurieren)
          - [**Wertkomponente**](#Wertkomponente-konfigurieren)
          - [**iFrame - Komponente**](#iFrame---Komponente-konfigurieren)
          - [**Bildkomponente**](#Bildkomponente-konfigurieren)
        - [Query Konfiguration](#Query-Konfiguration)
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
![image](https://github.com/user-attachments/assets/eaaf898e-fd40-4a27-bf33-b5741d5785a5)
- Oben rechts auf **„Admin“** klicken, um zum Adminbereich weitergeleitet zu werden. 

- Im Menü oder in der Management View **„Datenanbindung“** auswählen.
![image](https://github.com/user-attachments/assets/bbed158c-94ec-4cc5-8911-49a02bf173b8)

- Optionen:
  1. Auf **„Neue erstellen“** klicken
  2. Auf das Symbol klicken für **„kopieren“** und somit eine bestehende Konfiguration kopieren, um die anzupassen
  3. In die eigene Plattform gehen, um diese zu erweitern oder anzupassen

![image](https://github.com/user-attachments/assets/eb38ef1b-f7df-43ab-9f14-cf5ba7d93c9f)

- Folgende Informationen eingeben:
  - Name, Type, Client ID, Client Secret, App User, App User Password, Auth URL, Live URL, Time Series URL, Collection/ Services
  - d.	Collections / Services wird mit jeder neuen Datenservice des Plattformanbieter erweitert. Das bedeutet, dass gegebenenfalls erneut ein Service reinkopiert werden muss. Diese Information stellt der Plattformanbieter bereit.
  - Wenn alle Daten eingetragen wurden, muss auf **„speichern“** geklickt werden. 


---

## Einstellungen von Informationen, Impressum und Datenschutzerklärung
![image](https://github.com/user-attachments/assets/35d2e384-1f89-47af-ac0f-63b3ac7dbca6)

- Im Menü oder in der Management View auf **„Allgemein“** klicken.
- URL für Informationen, Impressum und Datenschutzerklärung hinterlegen und speichern.
- Es kann die Funktionalität **„Farbschema-Wechsel erlauben“** über das Kästchen aktiviert werden.
- Im Header gibt es einen Info-button, der für übergeordnete Informationen genutzt werden kann. In dem Freitextfeld kann dieses eingetragen und formatiert werden. Wenn dieser befüllt wird und der Button im Header geklickt wird, erscheint eine Informationskachel, die diese Informationen enthält.

---

## Globale Einstellungen – allgemeines CI-Design

### Einstellung des allgemeinen Layouts

**Einstellung**

![image](https://github.com/user-attachments/assets/e1d67b2f-f6ae-4ade-b127-2d257b4f50c5) 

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

Alle Bereiche werden entsprechend des vorliegenden CI- bzw. Styleguide mit **„HEX“** und **„RGB“** - Werten eingestellt. 
Über die Aktivierung des Hakens **„Infobuttons anzeigen“** wird entschieden, ob Schaltflächen in rechts, oben an den Panelen in der mobilen Ansicht angezeigt werden, oder nicht angezeigt werden. 

### Styling des allgemeinen Dashboards

**Einstellung**

![image](https://github.com/user-attachments/assets/fd4220e9-e799-4ae3-9791-34a17f5866ba)

**Anzeige**

![image](https://github.com/user-attachments/assets/16cdd2a4-e46f-459b-af91-40997562ee0c)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Dashboard“** auswählen.
- Anpassbare Bereiche:
8. Primäre und sekundäre Hintergrundfarben
9. Schriftgrößen der Headline

Zusätzlich ist der **„Dashboard Informationstext“** in Schriftgröße und Schriftfarbe anpassbar.

### Styling der allgemeinen Panele

**Einstellung**

![image](https://github.com/user-attachments/assets/8a1b2292-358b-4a39-a9f0-d99f4ddf1bf2)

**Anzeige**

![image](https://github.com/user-attachments/assets/b00f7e0b-46da-4822-b6dc-38ebfaa2efcb)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Panel“** auswählen.
- Anpassbare Bereiche:
10. Primäre Hintergrundfarben
11. Rahmenfarben und Größen
12. Schriftgrößen der Header

Zusätzlich wird über das Setzen des entsprechenden Häkchens entschieden, ob die Panelüberschrift in fettem (bzw. "bold") Font angezeigt wird.
Die Einstellungen müssen final mit dem Button **„Speichern“** gespeichert werden. 

### Styling der allgemeinen Widgets

**Einstellung**

![image](https://github.com/user-attachments/assets/0e7e97e6-90e6-47e0-9397-8d01bb4a5bbb)

**Anzeige**

![image](https://github.com/user-attachments/assets/8e7f5420-5381-48e1-9c5c-b1a79ed8350b)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Widget“** auswählen.
- Anpassbare Bereiche:
13. Primäre Hintergrundfarben
14. Rahmenfarben
15. Widget Border Size, Widget Border Radius, Widget Headline Fontsize, Widget Subheadline Fontsize

Zusätzlich wird über das Setzen des entsprechenden Häkchens entschieden, ob die Widgetüberschrift in fettem (bzw. "bold") Font angezeigt wird.
Die Einstellungen müssen final mit dem Button **„Speichern“** gespeichert werden.

### Styling der allgemeinen Komponenten

![image](https://github.com/user-attachments/assets/277dc9e2-12d1-44bf-957f-f5b26c1f2d92)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **"Component"** oder **„Komponente“** auswählen.
- Komponenten wie Diagramme, Slider und Karten können individuell angepasst werden.

| Komponente: Informationen     |                          |
|---------------------|-----------------|
| Subkomponente                 | Styling                  |
| Text                          | ![image](https://github.com/user-attachments/assets/be47f6c6-6703-4a8a-84f3-c50344fdcf87) |
| Text mit Icon                 | ![image](https://github.com/user-attachments/assets/731f76d6-9062-4d1d-9f2a-98d4ac5fbbab) |
| Komponente: Diagramme         |                          |
| Subkomponente                 | Styling                  |
| 180°- Chart                   | ![image](https://github.com/user-attachments/assets/bcc08c32-2ab2-4205-b6bd-19195261c1b2) |
| 360°- Chart                   | ![image](https://github.com/user-attachments/assets/da3b6a27-a207-4b6b-bbf4-35342dc7d76d) |
| Stageable - Chart                   | ![image](https://github.com/user-attachments/assets/b0d7489a-b5be-4dfe-a332-d3c2be142351) |
| Linien - Chart                   | ![image](https://github.com/user-attachments/assets/317a483f-cee1-4ac6-9d9a-19f7556ebaf8) |
| Balken - Chart                   | ![image](https://github.com/user-attachments/assets/ff957486-57ac-4b9a-81f5-2dd14388384c) |
| Pie - Chart                   | ![image](https://github.com/user-attachments/assets/cdda35b3-a6a8-4053-af7e-87f1bc9cb292) |
| Measurement                   | ![image](https://github.com/user-attachments/assets/b3086838-fdaf-4c31-ae5b-3eb130ff52af) |
| Komponente: Slider     |                          |
| Subkomponente                 | Styling                  |
| Farbiger Slider                   | ![image](https://github.com/user-attachments/assets/c44cca09-4454-41c8-808c-cd217166b8f1) |
| Slider Übersicht                  | ![image](https://github.com/user-attachments/assets/4519bca0-d999-46b9-b9e4-6ca3e725a913) |
| Komponente: Wetterwarnungen     |                          |
| Subkomponente                 | Styling                  |
| Wetterwarnungen                   | ![image](https://github.com/user-attachments/assets/8e978759-5c42-44a9-af4b-6dc60087573e) |
| Komponente: Wert     |                          |
| Subkomponente                 | Styling                  |
| Wert                   | ![image](https://github.com/user-attachments/assets/be983c16-3939-4717-ad32-56b9e8601fc6) |

- Änderungen können in der Vorschau überprüft werden. Weitere spezifische Individualisierungen sind in der dedizierten Widget-Erstellung möglich. 
- Die Einstellungen müssen final mit dem Button **„Speichern“** gespeichert werden.

### Styling der allgemeinen Logos

**Einstellung**

![image](https://github.com/user-attachments/assets/3dcd777e-b51c-4379-ac6f-c7555183e6dd)

**Anzeige**

![image](https://github.com/user-attachments/assets/ebf3c994-67ca-4f0f-a5ab-fc016b861f87)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Logo“** auswählen.
- Es gibt die Möglichkeit ein Header Logo und/oder ein Menü bzw. Sidebar-Logo anzuzeigen. 
- Anpassbare Bereiche:
16. Header-Logo
17.  Menü- und Sidebar-Logos

### Styling der allgemeinen Schriftarten

![image](https://github.com/user-attachments/assets/793cc8cc-7729-4ebe-84dc-5174aa3c9553)

- Im Menü in der Management View auf **„Farbgestaltung“** klicken.
- Den Tab **„Schriftarten“** auswählen.
- Anpassbare Bereiche:
  - Schriftfamilien, verfügbar ist: Helvetica, Arial, Verdana, Tahoma, Grill Sans, Times New Roman, Georgia, Palatino, Courier, Lucida, Monaco
  - •	Schriftfarben für: Kopfzeile bzw. Header, Menü, Dashboard, Panel, Widget, Allgemein

---

## Dashboards anlegen und konfigurieren

### Neukonfiguration eines leeren Dashboards
### Erstellen von Widgets

- Im Menü auf **„Widgets“** klicken.

![image](https://github.com/user-attachments/assets/d5aa00a4-9a30-41d0-92ad-d7312b0db557)

- Oben rechts **„Neu erstellen“** wählen und Widget konfigurieren:

![image](https://github.com/user-attachments/assets/bea771b2-d3e5-4196-b655-b344125e0f79)

Der Widget Wizard besteht aus drei Bereichen: 1. **„Allgemeine Informationen“**,  2. **„Tab Konfiguration“**,  3. **„Query Konfiguration“**

---

#### **1. Allgemeine Informationen** ausfüllen

![image](https://github.com/user-attachments/assets/b3585936-195c-40da-8e60-1a38c3b2add1)

- Name des Widgets
- Möglichkeit, den Widgetnamen anzuzeigen oder nicht anzuzeigen über das Setzen des entsprechenden Hakens
- Möglichkeit, Beschreibungen einzufügen: Nicht sichtbar im erstellten Dashboard. Sie ist lediglich relevant für Kommentare und Beschreibungen des Erstellers in der Verwaltungsansicht im Widget Wizzard
- Name für die Subheadline
- Größeneinstellung der Widgetkachel
  * Höhe: Beliebig einstellbar, ausgenommen für Diagrammkomponenten. Diese haben einen Mindestwert von 400
  * Breite: Mögliche Breiten sind 1/3, 1/2 , 2/3, 3/3
- Rollenbasierte Sichtbarkeit (Lese-Rechte, Schreibe-Rechte) durch das Setzen des entsprechenden Häkchens aktivieren.
- Möglichkeit des Setzens von Icons über das Dropdown-Menü
- Möglichkeit, das Teilen von Widgets zuzulassen, durch das Setzen des entsprechenden Häkchens.
- Möglichkeit, den Datenexport zuzulassen, durch das Setzen des entsprechenden Häkchens. 

### Konfiguration von Komponenten
#### **2. Tab Konfiguration** ausfüllen
In Bereich "Tab Konfiguration" den Komponententyp auswählen und konfigurieren
- Es wird die gewünschte Komponente über das Dropdown Menü ausgewählt
- Bei Komponenten mit unterschiedlichen Typen (vorher Subkomponente) wird der Typ ebenfalls über ein weiteres Dropdown Menü ausgewählt
- Die erstellte Konfiguration kann in der Vorschau rechts in der Kachel geprüft werden

#### Informationskomponente I konfigurieren
![image](https://github.com/user-attachments/assets/62de3404-11bb-4437-9855-baf65e594ec4)

- Komponente **„Informationen“** auswählen.
- Typ **„Text“** hinzufügen:
  Es sind die Grundlegenden Textbearbeitungsfunktionalitäten verfügbar
  * Dick - Bold, Kursiv - Italic, Unterstrichen - Underlined, Monospace, Exponenten, Indexzahlen
  * Aufzählungen als Zahl und Punkt
  * Größenformate
  * Textversatz
  * Textpositionen (linksbündig, zentriert, rechtsbündig, block)
  * Hinterlegen von Hyperlinks
  * Schriftfarbe
  * Farbe Schriftmarker
  * Embedded Links
  * Icons
  * Bilder Einfügen (Hinweis: Eingefügten Bildern können Links zugewiesen werden, sodass diese als Schaltflächen bzw. Buttons innerhalb von Panelen einsetzbar sind)

- Im Anschluss speichern

#### Informationskomponente II konfigurieren
![image](https://github.com/user-attachments/assets/1d9c24e3-6658-44ea-8daf-8d08a85e5e8a)

- Komponente **„Informationen“** auswählen.
- Typ **„Icon mit Link“** hinzufügen:
  * Auswahl eines Icons
  * Auswahl der Farbe des Icons
  * Text für die Iconbeschriftung mit den oben genannten Textbearbeitungsoptionen
  * URL-Bereich für das Hinterlegen der Verlinkung 
- Im Anschluss speichern

#### Diagrammkomponente I konfigurieren
![image](https://github.com/user-attachments/assets/43639af3-9154-4e9a-af02-86ad7957fe87)

- Komponente **„Diagramm** auswählen.
- Typ **„180° Diagramm oder 360° Diagramm“** hinzufügen:
  - Minimalwert und Maximalwert festlegen.
  - Einheit eintragen
  - Weitere Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
- Das 180° Diagramm und das 360° Diagramm benötigen eine Query Konfiguration
- Im Anschluss speichern

#### Diagrammkomponente II konfigurieren
![image](https://github.com/user-attachments/assets/28145ff2-2b23-4828-aa82-d481fea7476d)

- Komponente **„Diagramm** auswählen.
- Typ **„Stageable Chart“** hinzufügen:
  - Minimalwert und Maximalwert festlegen.
  - Einheit eintragen
  - Festlegung der „Number of Tiles“ bzw. Anzahl der Felder. Die Anzahl der Felder bestimmt die Stufenwerte, somit auch die Stufenwerte. 
Hinweis: Es ist zu empfehlen, dass der Anzahl der Felder ein Teiler des Min. & Max Intervalls ist. So werden Dezimalstellen vermieden. 
  - Es können die Farben (HEX & RGB) der Skale und ihre Grenzwerte in den **„Statischen Werten“** hinterlegt werden.
  - Den Zahlen und Farben können Interpretative Texte und Icons zugeordnet werden. Diese werden über „Markierungen statische Werte“ definiert. Hier sind die Farben (HEX & RGB) der Texte und Icons sind individualisierbar. 
  - Über das „Plus“ werden Werte (statisch oder Markierungen) erweitert und über das „Minus“ wieder entfernt. 
  - Weitere Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
- Das Stageable Chart benötigt eine Query Konfiguration (wird im kommenden Teil "Query Konfiguration" erklärt)
- Im Anschluss speichern

#### Diagrammkomponente III konfigurieren
![image](https://github.com/user-attachments/assets/4a3cce1d-1b23-4da6-ad83-64ef3cb3f86f)

- Komponente **„Diagramm** auswählen.
- Typ **„Kuchendiagramm“** oder **"Pie Chart"** hinzufügen:
  - Möglichkeit, ob ein Bilddownload zugelassen wird über das Setzen des entsprechenden Häkchens.
  - Alle Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
  - Der Stageable Chart benötigt eine Query Konfiguration
- Im Anschluss speichern

#### Diagrammkomponente IV konfigurieren
![image](https://github.com/user-attachments/assets/63fa4092-f029-46bf-a01e-5b82dc8c3bb0)

oder

![image](https://github.com/user-attachments/assets/20df4a42-8a4e-447c-bdf6-27e1b1622dd1)

- Komponente **„Diagramm** auswählen.
- Typ **„Liniendiagramm und Balkendiagramm“** oder **"Line Chart und Bar Chart"** hinzufügen:
  * Festlegung der X-Achsenbeschriftung
  * Festlegung der Y-Achsenbeschriftung
  * Möglichkeit die Datumsanzeige der X-Achse einzustellen (Standard, nur Jahr, nur Monat (Jahr bei Jahreswechsel))
  * Möglichkeit der Aktivierung einer Legende über das Setzen des entsprechenden Hakens. Die Legende erscheint oberhalb des Diagramms. Elemente der Legende können durch klicken aktiviert und deaktiviert werden, so dass ein gezielter Vergleich einzelner Wertereihen möglich ist.
  * Möglichkeit der Aktivierung eines Filters über das Setzen des entsprechenden Hakens. Der Filter zieht sich seine Elemente aus den Sensorattributen. So könne verschieden Attribute eines Sensors über mehrere Standorte verglichen werden. Diese werden in der Query Konfiguration ausgewählt.
  * Möglichkeit, ob ein Bilddownload zugelassen wird über das Setzen des entsprechenden Häkchens. 
  * Möglichkeit der Aktivierung eines Zooms über das Setzen des entsprechenden Hakens.

  * Möglichkeit der Skalierung der Y-Achse über das Setzen des entsprechenden Hakens. So kann ein Minimalwert und ein Maximalwert eingetragen werden.
    ![image](https://github.com/user-attachments/assets/f7d591dc-0141-4840-9c43-b97e6a2025fa)

  * BESONDERHEITEN LINIENDIAGRAMM: 
    * Möglichkeit der Umstellung der Linien zu einem Stufengraphen durch das Setzen des entsprechenden Hakens. 
      ![image](https://github.com/user-attachments/assets/7e0d0463-1c62-40bc-9a3b-2a658ae0d19f)

    * Möglichkeit der Aktivierung eines Zooms für die Y-Achse über das Setzen des entsprechenden Hakens.
      ![image](https://github.com/user-attachments/assets/d6fb9ca3-52df-408c-8dd9-2c786645070e)

    * Möglichkeit der Aktivierung einer gestapelten Farbgebung zwischen Linien über das Setzen des entsprechenden Hakens.
      ![image](https://github.com/user-attachments/assets/b31bf388-5638-4407-9ebb-84dab781331d)

  * BESONDERHEITEN BALKENDIAGRAMM: 
    * Möglichkeit der Umstellung der nebeneinander angeordneten Balken zu gestapelten Balken durch das Setzen des entsprechenden Hakens. 

  * Es können Grenzwertlinien als statische Werte hinzugefügt werden. Deren Farben (HEX & RGB) sind individualisierbar.
  * Über das „Plus“ werden statische Werte erweitert und über das „Minus“ wieder entfernt. 
  * Das Linien- und Balkendiagramm benötigen eine Query Konfiguration
  * Im Anschluss speichern

#### Diagrammkomponente V konfigurieren
![image](https://github.com/user-attachments/assets/60968187-8646-44e3-a013-c956e85a1316)

- Komponente **„Diagramm** auswählen.
- Typ **„Messungen“** hinzufügen:
  * Festlegung der Einheit
  * Festlegung des Warnungslimits
  * Festlegung des Alarmlimits
  * Festlegung der Maximum Werte
  * Weitere Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
  * Das Diagramm „Messungen“ benötigt eine Query Konfiguration
- Im Anschluss speichern

#### Sliderkomponente I konfigurieren
![image](https://github.com/user-attachments/assets/6c37ca3a-fa58-44a8-8ada-b3986e06b1fc)

- Komponente **„Diagramm** auswählen.
- Typ **„farbiger Slider“** hinzufügen:
  - Minimalwert und Maximalwert festlegen.
  - Festlegung der Einheit
  - Es können Statische Schwellwerte bestimmt werden. Für diese werden ebenfalls das Minimum und Maximum des Schwellintervalls definiert und mit einem Icon versehen. Diese erhalten ebenfalls ein Label. 
  - Es können die Farben (HEX & RGB) der der Label und die Schwellintervalle in den Statischen Werten hinterlegt werden.
  - Den Zahlen und Farben können Interpretative Texte und Icons zugeordnet werden. So werden gemessene Daten, den vorher gesetzte, statische Schwellwerten zugeordnet. Diese werden über „Markierungen statische Werte“ definiert. Hier können auch die Farben (HEX & RGB) der Texte und Icons sind individualisierbar. Durch das eingetragene Value können die Icons in der Vorschau positioniert werden. Das Label erhält im Weiteren ihr Attribut. Diese können gleich sein oder Leer gelassen werden
  - Über das „Plus“ werden Werte (statisch oder Markierungen) erweitert und über das „Minus“ wieder entfernt. 
  - Weitere Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
  - Der Slider benötigt eine Query Konfiguration
- Im Anschluss speichern

#### Sliderkomponente II konfigurieren
![image](https://github.com/user-attachments/assets/257491af-5847-4b28-80c8-ef34ee37b870)

- Komponente **„Diagramm** auswählen.
- Typ **„Slider Übersicht“** hinzufügen:
  - Für diesen Komponententypen muss eine Query Konfiguration vorgeschaltet durchgeführt werden. Erst dann können die richtigen dynamischen Attribute gesetzt werden. Diese sind:
  * Aktuelle Auslastung
  * Maximale Auslastung
- Im Anschluss speichern

#### Kartenkomponente konfigurieren
![image](https://github.com/user-attachments/assets/7d864c00-7ff2-4e25-bcfd-c15ff19a6fe0)

![image](https://github.com/user-attachments/assets/82e7d7d9-073c-4578-8344-09ad63c11802)

- Komponente **„Karte"** auswählen.
- Karten Typ: **"Kombinierte Karte": 
  - Diese Komponente fügt zwei Karten (Sensorgruppen) in einer Karte zusammen. Die erstellten Seitenbannereinstellungen der Ursprungskarte werden übernommen. Die kominierte Karte filtert nach den Ursprungskarten, somit Sensorgruppen. 
- Karten Typ **„Pin“** hinzufügen:
  -Der Karte benötigt in jedem Konfigurationsgrad eine Query Konfiguration.
- Mit dem Setzen des entsprechenden Hakens können Popups (Seitenbanner), Scrollfunktionen, Zoomfunktionen, Filter und Legende auf der Karte aktiviert werden.
  * Setzen des dynamisch einfahrenden Seitenbanners
    * Für diese Teilkonfiguration muss eine Query Konfiguration vorgeschaltet durchgeführt werden. Erst dann können die richtigen dynamischen Attribute 
    * für die Komponenten auf dem Seitenbanner gesetzt werden. 
    * Auswahl der Komponente, die auf dem Seitenbanner angezeigt wird. Jede Komponente wird in reduzierter Form angelegt. Es gibt eine reduzierte Auswahl an Komponenten. In Version 1.0.4: 
      * Informationen (Text und Text mit Icon)
      * Diagramm (180°-Chart, Stageable Chart, reduziertes Liniendiagramm und reduziertes Balkendiagramm)
      * Wert mit dynamischen Interpretationselementen
      * Bild (als Sensorattribut und URL)
      * Buttons (Jumpoff URL und Jumpoff Sensor Attribute)
    * Über das „Plus“ werden Komponenten erweitert und über das „Minus“ wieder entfernt. 
    * Über das „Pfeil“ kann die Reihenfolge der Komponenten innerhalb des Seitenbanners verschoben werden.
  * Setzen eines Filters
    * Für diese Teilkonfiguration muss eine Query Konfiguration vorgeschaltet durchgeführt werden. Erst dann können die richtigen dynamischen Attribute für den Filter gesetzt werden. 
  * Setzen einer Legende
    * Auf der Legende erscheinen die Pins. Idealerweise haben die Pins auf der Karte und die Pins in der Legende die gleiche Farbe (HEX & RGB) und das gleiche Icon. Beides kann im Dashboard individualisiert werden.
    * Möglichkeit der Aktivierung eines Filters über das Setzen des entsprechenden Hakens. Der Filter zieht sich seine 
    * Über das „Plus“ werden Elemente der Legende erweitert und über das „Minus“ wieder entfernt. 
    * In der Legende kann ein Haftungsausschluss hinterlegt werden
- Anzeigemodi für Pins
Es ist möglich auszuwählen „Nur Pin“, „Nur geometrische Form“, „Kombinierter Pin und geometrische Form“
  * Der Pin gibt die Position klar wieder und die geometrische Form erzeugt die schwellenwertabhängig eingefärbten Raster der Heat Map.
  * Als geometrische Form können ausgewählt werden: Quadrat, Rechteck, Kreis, Hexagon
  * Die Größe der geometrischen Form wird über „Formgröße“ eingestellt
  * Die Formfarbe kann auf einen Farbton eingefärbt werden, um Bereich zu markieren.  
  * Für die Pins werden unter „Marker Optionen“ die Grundfarbe und die aktive Farbe ausgewählt. Anschließend wird ein Icon ausgewählt und mit einer Farbe (HEX & RGB) versehen. 
- Kartenstyles
  * Standardmäßig wird die Leaflet Ansicht von Open Street Map eingesetzt
  * Es besteht die Option WMS Layer URL und die das direkte WMS Layer über die Datenplattform einzubinden
- Zoomoptionen
Für die Kartenansicht definiert werden
  * Maximaler Zoom
  * Minimaler Zoom
  * Standard Zoom
  * Latitude
  * Longitude
- Im Anschluss speichern

#### Wetterwarnungen konfigurieren
![image](https://github.com/user-attachments/assets/4e82be76-149e-4687-b0ed-98a3efa75a81)

- Komponente **Wetterwarnungen** auswählen.
- Für diesen Komponententypen muss eine Query Konfiguration vorgeschaltet durchgeführt werden. Erst dann können die Warnungen und Hinweise über die Plattform geladen werden 
- Alle Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
- Im Anschluss speichern

#### Kombinierte Komponenten konfigurieren
![image](https://github.com/user-attachments/assets/43b0a060-8059-484b-a1cc-158202e1c7b4)

- Komponente **Kombinierte Komponente** auswählen.
- Dieser Komponententyp soll bereits bestehende/erstellte Widgets übereinander anordnen
- Diese können bei „Widget für obere Position“ und „Widget für untere Position“ ausgewählt werden
- Zusätzliche Widgets können über den Button "Widget hinzufügen" implementiert werden. Über das "minus" Symbol werden Widgets wieder entfernt.
- Es wird über das Dropdown Menü unter "Layout" ausgewählt, ob die Widgets Nebeneinander oder Untereinander angeordnet werden. 
- Im Anschluss speichern

#### Wertkomponente konfigurieren
![image](https://github.com/user-attachments/assets/dfed0dbd-a9b0-4459-a89e-d5f999c86856)

- Komponente **Wert** auswählen.
- Festlegung der Einheit
- Festlegung der angezeigten Dezimalstelle
- Es können Statische Schwellwerte bestimmt werden. Es wird eine Farbe (HEX & RGB) für das optionale Label festgelegt.
- Den Zahlen und Farben können Interpretative Texte und Icons zugeordnet werden. So werden gemessene Daten, den vorher gesetzte, statische Schwellwerten zugeordnet. Diese werden über **„Markierungen statische Werte“** definiert. Hier können auch die Farben (HEX & RGB) der Texte und Icons sind individualisierbar. Durch das eingetragene Value können den Messwerten eine schwellwertabhänge Farbe und Icon zugeordnet werden. Diese können gleich sein oder Leer gelassen werden
- Über das **„Plus“** werden Werte (statisch oder Markierungen) erweitert und über das „Minus“ wieder entfernt. 
- Weitere Gestaltungselemente wurden übergeordnet für das ganze Dashboards eingetragen (Siehe Kapitel XX)
- Die Wertkomponente benötigt eine Query Konfiguration
- Im Anschluss speichern

#### iFrame - Komponente konfigurieren
![image](https://github.com/user-attachments/assets/1feb8033-cc2f-4e98-9789-b77d0962dd49)

- Komponente **iFrame** auswählen.
- Dieser Komponententyp soll eine andere Webseite oder ein anderes Drittsystem (wie "Starkregensimulationskarten") in das Widget einbetten, welches innerhalb des Widgets bedient werden kann 
- Diese kann über ihr URL eingetragen werden
- Im Anschluss speichern

#### Bildkomponente konfigurieren
![image](https://github.com/user-attachments/assets/c9cbbde0-8f40-494e-a4d3-38c690b7fc55)

- Komponente **Bild** auswählen.
- Bilder können über ihre URL oder das Hochladen einer Datei hinterlegt werden
- Es ist möglich eine Aktualisierungsintervall in Sekunden für die URL zu hinterlegen. Hierfür muss das entsprechende Haken gesetzt werden.
- Es ist möglich ein Jump-Bild durch das Setzen des entsprechenden Hakens zu aktivieren. Dabei wird das Bild mit einem Button versehen. So agiert das Bild als anklickbares „Button-Element“
- Im Anschluss speichern

### Query Konfiguration
Bei der Query Konfiguration wird ein „Sensor“ oder sonstige Datenquellen über die Plattform einem Widget zugeordnet. Somit werden die oben beschriebenen Komponenten mit Daten gefüllt und können in der eingestellten Konfiguration die Daten visualisieren. Die Datenplattform wurde bereit in Kapitel XX angebunden. 

![image](https://github.com/user-attachments/assets/fff4b250-1682-4ec7-973a-e8653836ad5f)

![image](https://github.com/user-attachments/assets/897a3650-a7a0-4901-a839-5bbc4dd04d9b)

- Auswahl der Datenquelle über ein Dropdown Menü. Mögliche Datenquellen wurden bereits in Kapitel XX angebunden und füllen das Dropdown. 
- Einstellen des Aktualisierungsintervalls
- **"Fiware-Service-Pfad"** ist voreingestellt. Nicht verändern.
- Auswahl der **"Fiware Services"**. Diese sind in der ausgewählten Datenplattform erstellt und werden aus dieser gefüllt.
- Auswahl der **"Fiware Typen"**. Diese sind in dem ausgewählten Fiware-Service erstellt und werden aus dieser gefüllt.
- Auswahl der **"Entäts-ID/Source"**. Diese sind in dem ausgewählten Fiware-Typen erstellt und werden aus dieser gefüllt.
- Auswahl des **"Attributs"**. Diese sind in dem ausgewählten Entitäts-ID/Sources erstellt und werden aus dieser gefüllt.
- Falls die oben genannten Dropdowns nicht automatisch laden, wird das „Refresh-Symbol“ recht gekicktt
- Ein **"Report Theshold Exceeding"** kann mit dem Setzen des entsprechenden Hakens aktiviert werden.
•	Reportnamen einstellen
•	Auslösenden Sensorwert einstellen
•	Trigger aus dem Dropdown auswählen. Möglich sind: **exceeding, falls below, equals**
•	E-Mailadresse hinterlegen
•	Email Text erstellen

### Suchen von bestehenden Widgets
![image](https://github.com/user-attachments/assets/fdf1a77d-558b-42ad-a635-1070df4bbf8d)

- Über Namen Suchen: Es wird ein Wort eingegeben, das in dem Widget-Namen vorkommt. Die Liste aktualisiert sich mit allen Elementen, die dieses Wort im Namen beinhalten.

![image](https://github.com/user-attachments/assets/c93ed96e-2734-43df-8559-7d5236d97626)
![image](https://github.com/user-attachments/assets/9857053d-d620-4458-9592-9f769aad1935)

- Über die Komponentenart suchen: in der nächsten Spalte kann über die Art der Komponente, wie "Diagramme" gefiltert werden. Die Liste aktualisiert sich mit allen Elementen, die diese Art der Komponente darstellen. Die Suche kann mit dem Typ der Komponente verfeinert werden, wie z.B. 180° Diagramm"

### Kopieren von bestehenden Widgets
![image](https://github.com/user-attachments/assets/50ff18d1-ecc0-4cea-88a9-c367779c029c)

- In der Widgetliste kann für das gewünschte Widget ganz rechts das **"Copy-Symbol"** in Grün gedrückt werden. Dies erzeugt das gleiche Widget mit voreingestellten Konfigurationen für: 
  * Allgemeine Informationen 
  * Tab Konfiguration
  * Query Konfiguration
- Das neue Widget wird mit dem Zusatz „…(Copy)“ gekennzeichnet. 
- Auf diese Weise muss lediglich die Query Konfiguration für eine neue Darstellung angepasst werden.

### Erstellen von Dashboardseiten
![image](https://github.com/user-attachments/assets/8d9e86ac-2793-4634-8da2-eab6eccf5ae6)

- Im Menü in der Management View auf **„Dashboardseiten“** klicken.
- Oben rechts auf **„Neu erstellen“** klicken.
![image](https://github.com/user-attachments/assets/e73367d9-e98a-450f-ac88-a3d2a3f3f5d0)

- Folgende Angaben eintragen (rechte Seite): 
  * Name der Dashboardseite. Einmal gesetzt erscheint diese in der späteren Menüstruktur, Auf der Dashboardseite als Titel und im Header
  * Schriftfarbe (HEX & RGB) des Namens
  * URL-Zusatz über die die Dashboardseite im Nachgang zu erreichen ist. 
  * Einstellen des Sichtbarkeit und Auswahl der entsprechenden, vordefinierten Rolle (Lese- und Schreibrechte), falls eine geschützte Ansicht gewählt wird. 
  * Auswahl des Types: Möglich sind Allgemein und Karte. Bei der Auswahl einer allgemeinen Seite werden die weiteren Schritte ausgeführt. Bei der Auswahl der Karte wird lediglich das bereits erstellt Kartenwidget ins Dropdownmenü gezogen.
  * Auswahl des Icons, der links neben dem Namen in der gleichen Farbe erscheint. 
  * Möglichkeit das Teilen der Dashboard-Seite zuzulassen über das Setzen des entsprechenden Hakens
  * Möglichkeit einen Datenexportbutton zu aktivieren über das Setzen des entsprechenden Hakens
  * Bei dem Typen „Karte“ nur noch auf Speichern drücken. 

- Aufbau der Dashboardseite (linke Seite)
![image](https://github.com/user-attachments/assets/54da9818-0ab6-4f73-a12c-858646803874)

  * Klicken auf **"Panel hinzufügen"**
![image](https://github.com/user-attachments/assets/25d0321b-241f-4fe2-ab4c-f4ce9d75da64)

  * Panelnamen eintragen 
  * Panelbreite einstellen. Möglich sind: 1/3, ½, 2/3, 3/3
  * Icon auswählen, dass neben dem Namen in der gleichen Farbe erscheint. 
  * Möglichkeit eine Infonachricht zu hinterlegen, die dauerhaft unten im Panel angezeigt wird
  * Möglichkeit eine Kachel mit allgemeinen Informationen zu aktivieren durch das Setzen des entsprechenden Hakens. Auf dem Panel rechts erscheint ein i Symbol, welches angeklickt werden kann. Es öffnet sich die Kachel mit der eingestellten Info.
  * Möglichkeit einen Jumpoff-Button zu generieren, mit dem Setzen des entsprechenden Hakens. Es wird eine Buttonbeschreibung eingefügt, ein Icon ausgewählt und die URL zum Absprungziel festgelegt.
  * Auswahl, ob für den Jumoff ein neuer Tab eröffnet, wird durch das Setzen des entsprechenden Hakens. 
  * Über Pfeilsymbole können die Panele auf der Dashboardseite verschoben und angeordnet werden.

- Füllen der Panele mit Widgets
![image](https://github.com/user-attachments/assets/7d4f83c2-02f6-41a8-afe5-8d100b50c578)

![image](https://github.com/user-attachments/assets/f006ffe4-4fa1-44ab-9051-f5d5d230d2b7)

In das erstellte Panel können über „+Widget hinzufügen“ ein bereits erstelltes Widget in das Panel gesetzt werden. Die Größeneinstellung des Widgets erfolgte bereit bei dessen Erstellung. Über Pfeilsymbole können die Widgets im Panel verschoben und angeordnet werden. Im Anschluss speichern. 

- Unerwünschte Dashboadseiten werden über das **„Mülleimer-Symbol“** gelöscht. 

### Zusammenführen von Dashboardseiten in einem Menü
![image](https://github.com/user-attachments/assets/4bcf7d49-e478-4bcf-83bf-e6d8c6c63c70)

- Im Menü in der Management View auf **„Menü“** klicken.

![image](https://github.com/user-attachments/assets/3bb01fae-8da7-4f74-b705-819af1e34b54)

- Menüelemente können verschoben (Pfeilsymbol) oder gelöscht (Mülleimersymbol).

![image](https://github.com/user-attachments/assets/0b7844cd-c755-452d-bbfd-b2276af3a2ad)

- Zunächst wird der „Elementtyp ausgewählt. Möglich sind „Dashboardseite“ und „Gruppe“

**Dashboardseite**
- Es wird über das Dropdown die bereits erstellte Seite ausgewählt
- Rechts haben wir die Möglichkeit die Seite direkt zu bearbeiten. 
- Die Menüschriftfarbe (HEX & RGB) kann eingestellt werden

**Gruppe**
- Die Gruppe erhält einen Namen
- Der Schriftfarbe (HEX & RGB) kann eingestellt werden. 
- Der Gruppe wird eine URL zugeordnet
- Möglichkeit ein Icon auszuwählen, das neben dem Gruppennamen erscheint.
- Möglichkeit eine Hoverfarbe (HEX & RGB) zu setzen
- Die Hoverfarbe kann im einen Farbverlauf umgewandelt werden, durch das setzen des entsprechenden Hakens 

- Änderungen werden automatisch gespeichert

- Über den Bereich „Anzeigen“ im Menü der Managementview erfolgt eine direkte Weiterleitung zum erstellten Dashboard. 
- Über den Bereich „Support“ erscheint ein Kontaktformular, welches eine direkte Kommunikation gewährleistet. 


### Bearbeiten bestehender Elemente
- Nach Aktivierung des **„Bearbeiten“-Modus** können Elemente direkt angepasst werden.
- Änderungen werden automatisch gespeichert.

---

## Kopieren bestehender Dashboardseiten
![image](https://github.com/user-attachments/assets/002bd5c3-ec02-4bf9-8c5d-6d76d7aef91f)

In der Liste Dashboardseiten kann für die gewünschte Dashboardseite ganz rechts des Copy-Symbols in Grün gedrückt werden. 
Dies erzeugt die gleiche Dashboardseite mit den voreingestellten Konfigurationen für
- Allgemeine Informationen
- Layout: Panele, Widgets etc. 
- Alle Widgets auf dieser Seite werden in der Widgetliste kopiert.
 
Die neue Dashboarseite und die neuen Widgets werden mit dem Zusatz „…(Copy)“ gekennzeichnet. 
Auf diese Weise müssen lediglich einzelne Elemente angepasst werden.

Am Ende speichern.

---

## Bearbeiten bestehender Elemente
Bestehende Elemente können direkt in der Dashboardansicht bearbeitet werden. 
![image](https://github.com/user-attachments/assets/19907f4d-f1e3-4e97-be9e-8b998d22bf73)

- Als Admin Einloggen
- Oben rechts den Slider „Bearbeiten“ Aktivieren. 

![image](https://github.com/user-attachments/assets/48b8d316-54b9-4aa7-8828-f7a5991ff44e)

Es erscheinen Stiftbuttons zum Bearbeiten der einzelnen Elemente, neben den Titeln.

Durch das Anklicken dieser wird man automatisch in das Bearbeitungsfenster von Dashbaordseiten und Widgets weitergeteilt. Der Nutzende spart sich alle Schritte über die Managementview. 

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

**Sinem Atilgan**  
E-Mail: [sinem.atilgan@edag.com](mailto:sinem.atilgan@edag.com)

# Widget Belegungskalender

Der Belegungskalender zeigt für jeden einzelnen Tag an, ob ein Fahrzeug (z. B. ein Bürgerbus) buchbar ist und für welche Art von Nutzung. Jeder Tag bekommt dafür eine Farbe.

<img width="100%" alt="Buergerbus-Kalender" src="https://github.com/user-attachments/assets/732d0aab-54f5-4d04-9ce5-db432a11925a" />

---

## Was der Kalender anzeigt

Pro Tag wird genau **ein** Zustand angezeigt. Es gibt drei mögliche Zustände plus leere Tage:

| Zustand | Bedeutung |
|---|---|
| **Privat** | Der Bus ist an diesem Tag für private Nutzung buchbar. |
| **Verein** | Der Bus ist an diesem Tag für Vereinsnutzung buchbar. |
| **Gebucht** | Der Bus ist an diesem Tag bereits vergeben. |
| *(leer)* | Der Bus ist an diesem Tag nicht buchbar. |

> **Wichtig:** Auch wenn an einem Tag mehrere Einträge hinterlegt sind, zeigt der Kalender nur den **ersten Eintrag des Tages** an. Es gibt keine Mischfarben und keine Halbtage.

---

## Woher die Daten kommen

Die Belegung wird **nicht** im Dashboard gepflegt, sondern im **Dienstplan der Anwendung PlanBar**. Das Dashboard liest den Dienstplan automatisch aus und stellt ihn als Kalender dar.

- **Eintragen und ändern:** immer in PlanBar
- **Anzeigen:** passiert automatisch im Dashboard
- Nach einer Änderung in PlanBar ist im Dashboard **nichts** nachzutragen

PlanBar: <https://gitlab.opencode.de/DEUTSCHLAND.DIGITAL/l4/planbar-fahrbar-frontend>

---

## Fahrer und Beifahrer

PlanBar ist eigentlich ein Dienstplan für Personen. Für den Belegungskalender wird dieses Prinzip zweckentfremdet:

- Als **Fahrer** wird der **Bus** eingetragen (z. B. „Bürgerbus Nord").
- Als **Beifahrer** wird die **Verfügbarkeit** eingetragen (Privat, Verein oder Gebucht).

Beides sind keine echten Personen, sondern sogenannte **virtuelle Teammitglieder**. Sie werden in PlanBar einmalig angelegt und danach immer wieder verwendet.

<img width="100%"  alt="Buergerbus-PlanBar" src="https://github.com/user-attachments/assets/2603b8ad-7c27-465f-96a4-236a935a66f7" />

### Die Namen müssen exakt stimmen

Damit das Dashboard die Einträge richtig zuordnet, müssen die Beifahrer **genau** nach diesem Schema angelegt sein:

| Feld | Eintrag |
|---|---|
| Nachname | `Nutzung:` (mit Doppelpunkt am Ende) |
| Vorname | `Privat` **oder** `Verein` **oder** `Gebucht` |

Daraus ergeben sich diese drei Beifahrer:

- Nutzung: Privat
- Nutzung: Verein
- Nutzung: Gebucht

> **Bitte beachten:** Groß- und Kleinschreibung, der Doppelpunkt und die genaue Schreibweise sind entscheidend. Schreibfehler wie „Nutzung" ohne Doppelpunkt oder „privat" klein geschrieben führen dazu, dass der Tag im Kalender leer bleibt – und damit als nicht buchbar erscheint.

Die **Namen der Busse** sind frei wählbar. Empfehlenswert ist eine Bezeichnung, die im Dashboard eindeutig wiedererkennbar ist.

<img width="100%" alt="Buergerbus-PlanBar3" src="https://github.com/user-attachments/assets/ddc029c4-6a63-452f-9a51-407e2688bc15" />

<img width="25%" alt="Buergerbus-PlanBar2" src="https://github.com/user-attachments/assets/74fcf265-ded4-4c39-97ed-f84ea4d2bb38" />

---

## Einen Tag zur Buchung freigeben

1. Dienstplan in PlanBar öffnen.
2. Gewünschten Tag auswählen.
3. Als **Fahrer** den Bus eintragen.
4. Als **Beifahrer** die Verfügbarkeit eintragen (Nutzung: Privat / Verein / Gebucht).
5. Speichern.

Der Tag erscheint anschließend im Dashboard in der zugehörigen Farbe.

**Einen Tag sperren:** Eintrag in PlanBar löschen. Der Tag ist danach leer und damit nicht buchbar.

---

## Das Widget im Dashboard einrichten

Einmalig beim Anlegen des Widgets.

<img width="50%" alt="Buergerbus-Config" src="https://github.com/user-attachments/assets/2861c155-cae5-4c92-aeee-aa98451cfc75" />

Einstellbar sind:

- **Bus:** Für welchen Bus dieser Kalender die Belegung zeigt. Zur Auswahl stehen die Fahrer-Namen aus PlanBar im Bereich der Datenquelle > Datenplattform > Datenreihe.
- **Anzahl der Monate:** Wie viele Monate gleichzeitig angezeigt werden.
- **Farben:** Welche Farbe für „Privat", „Verein" und „Gebucht" steht. Gut unterscheidbare Farben wählen und über alle Kalender hinweg einheitlich verwenden.

Für mehrere Busse wird pro Bus ein eigenes Widget angelegt.

---

## Datenplattform anlegen

Wichtig ist die Ressource **shifts**

<img width="677" height="977" alt="Planbar-Dataplatform" src="https://github.com/user-attachments/assets/0ac48f47-702c-45dd-805f-1cd4a4aa98d1" />

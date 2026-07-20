Das Nutzer- und Rollenmanagement sowie der Login des Smart City Dashboards erfolgen über **Keycloak**.

<img width="1112" alt="Admin-Rollen" src="https://github.com/user-attachments/assets/15645ef7-6880-4876-aede-7ab76ab148bc" />

# Adminbereich

Für den Adminbereich sind zwei Rollen definiert:

- **`scs-admin`**  
  Diese Rolle ist für redaktionelle Aufgaben vorgesehen. Nutzer mit dieser Rolle dürfen:
  - Widgets anlegen und bearbeiten  
  - Dashboards anlegen und bearbeiten  

- **`scs-super-admin`**  
  Diese Rolle verfügt über erweiterte administrative Rechte. Zusätzlich zu den Funktionen des `scs-admin` darf ein Super-Admin:
  - die Farbgestaltung des Dashboards konfigurieren  
  - Einstellungen der Datenplattform vornehmen

# Module & Features

Manche Module oder Features benötigen zusätzliche Rollen

- **`scs-project-admin`**
  Diese Rolle wird für Projekt-Administratoren im [Module Bau- & Verkehrsprojekte](https://github.com/triveme/smartcity-dashboard/wiki/Modul-Bau%E2%80%90-und-Verkehrsprojekte) benötigt





# Mandantenzuordnung

Da das Smart City Dashboard mandantenbasiert arbeitet, muss jedem Benutzer ein Mandant zugewiesen werden.  
Die Zuordnung erfolgt über ein Benutzerattribut mit dem Namen **`mandator_code`**, in dem die **ID des Mandanten** hinterlegt wird.

<img width="966" alt="mandator_code" src="https://github.com/user-attachments/assets/1bf355b8-d75f-4d1a-96b4-69817deef05f" />

Damit dieses Benutzerattribut im **Access Token** des Nutzers verfügbar ist, muss für den Client **`scs-frontend`** ein entsprechender **Token Mapper** konfiguriert werden.

Die Konfiguration kann auf zwei Arten erfolgen:
- im **Dedicated Client Scope** des Clients oder  
- in einem **zusätzlichen Client Scope**, der dem Client zugewiesen wird  

<img width="1610"  alt="client-scope0" src="https://github.com/user-attachments/assets/a213a225-8365-4d87-ad0b-31366653cd6d" />

<img width="1631"  alt="client-scope1" src="https://github.com/user-attachments/assets/b0dbe9fa-8df7-40e0-a8a1-a2081d25b6cc" />

<img width="1099" alt="client-scope2" src="https://github.com/user-attachments/assets/9d53938a-b7cf-42fb-952f-448eaa69edca" />

## Mandantenprüfung umgehen

Die Mandantenprüfung kann umgangen werden, in dem man folgende Umgebungsvariable setzt:

**`NEXT_PUBLIC_IGNORE_TENANT_CHECK=true`**

# Geschützte Dashboards

Es besteht die Möglichkeit, Dashboards durch einen Login zu schützen.  
Hierfür können Dashboards so konfiguriert werden, dass sie nur für Benutzer mit bestimmten Rollen sichtbar sind.

Der Redakteur, der ein geschütztes Dashboard anlegt oder bearbeitet, muss selbst über die entsprechende Rolle verfügen.

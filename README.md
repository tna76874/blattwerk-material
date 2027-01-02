# blattwerk-material

Arbeitsblätter, Lösungen und Quizrunden zu [Blattwerk](https://github.com/tna76874/blattwerk), **verschlüsselt**, und offene Erklärvideos. Die Arbeitsblätter lesen kann nur ein
[Treffpunkt-Server](https://github.com/tna76874/blattwerk-treffpunkt) mit einem Schlüssel, der für ihn ausgestellt wurde. Einrichten:
[SERVER.md](https://github.com/tna76874/blattwerk-treffpunkt/blob/main/docs/SERVER.md#arbeitsblätter-für-lehrkräfte).

| Ort | Inhalt |
|---|---|
| `stand.json` | Welches Verzeichnis zu welchem Commit von Blattwerk und Lernmodell gehört, unterschrieben (Ed25519) |
| `schluessel/` | Ein Schein je ausgestelltem Schlüssel. Er öffnet die Verzeichnisse nur mit diesem Schlüssel |
| `erklaervideos/` | Erklärvideos mit Untertiteln, **nicht verschlüsselt**: Jeder darf sie ansehen, Blattwerk holt sie von hier |
| `objekte/` | Verzeichnisse und Dateien, jede einzeln mit AES-256-GCM verschlüsselt, benannt nach ihrer Prüfsumme |

Alles hier wird erzeugt, von Hand ändert man nichts.

Die Erklärvideos stehen unter CC BY-NC-SA 4.0 wie die Inhalte von Blattwerk. Die Stimme spricht ein Computer; Modell und Vorlage nennt jedes Video am Anfang.

<!-- Statistik: erzeugt von material.sh -->
## Was drin ist

**3.422 Arbeitsblätter**, Stand 2027-01-01.

| Fach | Arbeitsblätter | Zusatzmaterial | Drehmoment-Quizrunden |
|---|--:|--:|--:|
| Biologie | 265 | 124 | – |
| Chemie | 205 | 132 | – |
| Deutsch | 443 | 223 | 1.185 |
| Englisch | 399 | 223 | – |
| Ethik | 270 | 107 | – |
| Gemeinschaftskunde | 172 | 72 | – |
| Geografie | 244 | 131 | – |
| Geschichte | 244 | 101 | – |
| Informatik | 118 | 46 | – |
| Mathematik | 323 | 239 | 1.343 |
| Musik | 162 | 135 | – |
| Physik | 260 | 137 | – |
| WBS | 116 | 51 | – |
| Querbeet (fächerverbindend) | 147 | 73 | – |
| Luanti | 42 | 21 | – |
| Praktikum | 12 | – | – |
| **Insgesamt** | **3.422** | **1.815** | **2.528** |

Ein Querbeet-Blatt gehört zu mehreren Fächern und zählt nur einmal. Die Quizrunden haben zusammen 8.775 Fragen, 84 Runden gelten einer ganzen Einheit.

| Zu den Arbeitsblättern | Anzahl |
|---|--:|
| Lösungen | 3.422 |
| Lösungscodes | 373 |
| Arbeitshefte für die Klasse | 100 |
| Sammelbände | 100 |
| Jahresübersichten | 98 |
| Methodenkataloge | 2 |
| Übersichten | 349 |
| Stundenverlaufspläne | 370 |
| Einstiege und Material | 345 |
| Methodenmaterial | 349 |
| Hefteinträge | 6 |
| Versuche und Sicherheit | 22 |
| Weiteres Zusatzmaterial, vor allem zu Querbeet | 74 |
<!-- Ende der Statistik -->

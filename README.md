# Outils de planification pour LibreOffice · Planning tools for LibreOffice

**[🇫🇷 Français](#-français) · [🇬🇧 English](#-english)**

Trois outils gratuits qui tiennent chacun dans **un seul fichier HTML** : planning des congés, frise chronologique et diagramme de Gantt. Ils fonctionnent hors ligne, sans installation, et lisent directement vos tableaux LibreOffice Calc.

*Three free tools, each in **a single HTML file**: leave planner, timeline and Gantt chart. They work offline, with no installation, and read your LibreOffice Calc spreadsheets directly.*

---

## 🇫🇷 Français

### Les trois outils

| Outil | À quoi il sert |
|---|---|
| 📅 **[Planning des congés](planning-conges.html)** | Voir d'un coup d'œil qui est absent, quand, et combien de personnes restent présentes. Gère les demi-journées et les congés fractionnés. |
| 🕰️ **[Frise chronologique](frise-chronologique.html)** | Transformer une liste de dates en frise nette, à coller dans Writer ou Impress (SVG modifiable), ou à imprimer. Accepte les dates avant J.-C. |
| 📊 **[Diagramme de Gantt](gantt.html)** | Planifier un projet : phases, tâches, jalons, avancement, retards. Avec un vrai calendrier, sans les bidouilles d'un graphique Calc. |

![Planning des congés](captures/planning-fr.png)
![Frise chronologique](captures/frise-fr.png)
![Diagramme de Gantt](captures/gantt-fr.png)

### Points communs

- **Un seul fichier**, sans aucune dépendance : il s'ouvre par un double-clic, même sur un poste sans internet ni droits d'installation.
- **Vos données restent chez vous** : rien n'est envoyé sur internet. Elles sont enregistrées dans votre navigateur et rechargées à l'ouverture suivante.
- **Import direct** d'un fichier **ODS** (LibreOffice Calc) ou **CSV**. Chaque outil contient son propre **modèle ODS** téléchargeable, avec des listes déroulantes et un mode d'emploi.
- **Exporter en tableau** : au choix un classeur **ODS** prêt à l'emploi (en-tête en couleur, dates reconnues) ou un fichier **CSV** universel. Les deux se rouvrent dans Calc et se réimportent dans l'outil.
- **Impression / PDF** avec la fonction d'impression du navigateur.
- **Bilingue** : l'interface s'affiche en français ou en anglais selon la langue du navigateur. Le bouton **FR / EN** permet de changer.

### Utilisation

1. Téléchargez l'outil voulu depuis la page **[Releases](../../releases/latest)**. Vous pouvez aussi ouvrir le fichier sur GitHub et cliquer sur l'icône **« Download raw file »**.
2. Double-cliquez sur le fichier : il s'ouvre dans votre navigateur (Firefox, Chrome, Edge…).
3. À l'accueil, téléchargez le **modèle ODS**, remplissez-le dans LibreOffice Calc, puis glissez-le sur la page.

### Colonnes attendues

L'ordre des colonnes n'a pas d'importance : l'outil lit les noms d'en-tête.

| Outil | Colonnes | Règles |
|---|---|---|
| Planning des congés | Agent, Service, Type, Début, Début_demi, Fin, Fin_demi, Commentaire | Une ligne par période d'absence. Demi-journée : *Matin* ou *Après-midi* ; vide = journée entière. |
| Frise chronologique | Début, Fin, Titre, Catégorie, Description, Couleur | Fin vide = événement ; Fin remplie = période ; « aujourd'hui » = période en cours. Dates : `1789`, `07/1789`, `14/07/1789`, `52 av. J.-C.` |
| Diagramme de Gantt | Phase, Tâche, Responsable, Début, Fin, Avancement, Commentaire | Fin vide = jalon ◆. Avancement de 0 à 100. |

Les dates s'écrivent jour/mois/année (JJ/MM/AAAA).

### Bon à savoir

- **Jours fériés** : ce sont ceux de la France métropolitaine, calculés automatiquement. Ils sont désactivables dans le menu **⋯ Plus** du planning et du Gantt.
- **Impression** : si les couleurs n'apparaissent pas, cochez **« Imprimer les arrière-plans »** (ou « Graphiques d'arrière-plan ») dans la fenêtre d'impression. Décochez aussi les en-têtes et pieds de page.
- **Sauvegarde** : les données sont liées au navigateur et à l'ordinateur. Un rappel « 💾 Non sauvegardé » apparaît en haut tant que vos dernières modifications n'ont pas été exportées. Pour les conserver ou les partager, utilisez **Exporter en tableau**.
- **Confidentialité (planning des congés)** : n'indiquez que le type d'absence, jamais de motif médical. Un planning est fait pour être partagé et imprimé.

### Licence

[MIT](LICENSE) : libre d'utilisation, de modification et de partage, y compris dans un cadre professionnel.

---

## 🇬🇧 English

### The three tools

| Tool | What it does |
|---|---|
| 📅 **[Leave planner](planning-conges.html)** | See at a glance who is away, when, and how many people are still present. Handles half days and split leave. |
| 🕰️ **[Timeline](frise-chronologique.html)** | Turn a list of dates into a clean timeline, to paste into Writer or Impress (editable SVG) or to print. Handles BC dates. |
| 📊 **[Gantt chart](gantt.html)** | Plan a project: phases, tasks, milestones, progress, late tasks. With a real calendar, without spreadsheet-chart tricks. |

![Leave planner](captures/planning-en.png)
![Timeline](captures/frise-en.png)
![Gantt chart](captures/gantt-en.png)

### What they have in common

- **A single file** with no dependencies: double-click to open it, even on a computer with no internet access or install rights.
- **Your data stays with you**: nothing is sent over the internet. It is saved in your browser and reloaded the next time you open the tool.
- **Direct import** of an **ODS** (LibreOffice Calc) or **CSV** file. Each tool includes its own downloadable **ODS template**, with drop-down lists and instructions.
- **Export as table**: either a ready-to-use **ODS** spreadsheet (coloured header, dates recognised) or a universal **CSV** file. Both reopen in Calc and can be imported back into the tool.
- **Print / PDF** using the browser's print feature.
- **Bilingual**: the interface is shown in English or French depending on your browser's language. Use the **FR / EN** button to switch.

### How to use

1. Download the tool you want from the **[Releases](../../releases/latest)** page. You can also open the file on GitHub and click the **"Download raw file"** icon.
2. Double-click the file: it opens in your browser (Firefox, Chrome, Edge…).
3. On the welcome screen, download the **ODS template**, fill it in with LibreOffice Calc, then drop it onto the page.

### Expected columns

The order of the columns doesn't matter: the tool reads the header names.

| Tool | Columns | Rules |
|---|---|---|
| Leave planner | Agent, Department, Type, Start, Start_half, End, End_half, Comment | One row per period of absence. Half day: *Morning* or *Afternoon*; empty = whole day. |
| Timeline | Start, End, Title, Category, Description, Color | End empty = event; End filled in = period; "today" = ongoing period. Dates: `1789`, `07/1789`, `14/07/1789`, `52 BC` |
| Gantt chart | Phase, Task, Owner, Start, End, Progress, Comment | End empty = milestone ◆. Progress from 0 to 100. |

Dates are written day/month/year (DD/MM/YYYY). The French column names are accepted too.

### Good to know

- **Public holidays**: these are the holidays of mainland France, worked out automatically. You can turn them off in the **⋯ More** menu of the leave planner and the Gantt chart.
- **Printing**: if the colours don't show, tick **"Print backgrounds"** (or "Background graphics") in the print window. Untick headers and footers as well.
- **Backups**: the data is tied to the browser and the computer. A “💾 Not saved” reminder appears at the top as long as your latest changes haven't been exported. To keep it or share it, use **Export as table**.
- **Privacy (leave planner)**: only enter the type of absence, never a medical reason. A planner is meant to be shared and printed.

### Licence

[MIT](LICENSE): free to use, modify and share, including at work.

---

*Miguel Pineau · [GitHub mamipi972](https://github.com/mamipi972)*

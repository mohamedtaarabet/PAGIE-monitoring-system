# Development of the PAGIE project monitoring system

Two Excel tools for the project. One follows activities and results, the other follows 25 economic interest groups in the oases.

- **Program:** PAGIE project, Morocco
- **Tools and methods:** Excel · Power Query · Excel macros · Database design · Dashboards · Indicators · Results monitoring
- **Author:** [Mohamed Taarabet](https://mohamedtaarabet.github.io/)

![Overview of the groups, 2017 to 2020](images/groups-overview.webp)

*Overview of the groups, 2017 to 2020*

## Key figures

- **25** economic interest groups
- **8** provinces in 4 regions
- **7,937** member farmers in 2020

## Context

PAGIE supported the date-palm value chain by strengthening economic interest groups, which bring cooperatives and farmers together around 19 processing units. Following their progress meant tracking the same information for every group, year after year.

## What I did

I developed the monitoring system in Excel, with two tools. The first follows the action plan, the activities and the results. The second follows the groups, with databases, dashboards by theme, a profile for each group and a built-in user guide.

## Result

The project can compare targets and results for each expected result and each area. For the groups, six themes are followed over 2017 to 2020: overview, investment, storage, marketing, human resources and processing.

## How it was built

| Stage | How it works |
|---|---|
| Data sources | The project action plan, its activities and results, and yearly information on the 25 economic interest groups. |
| Preparation | Excel, with Power Query. In the groups tool, each theme has its own processing sheet, kept separate from the raw data and from the display. |
| Data model | Activities are linked to an intermediate result and a project result. For the groups, there is one database per theme, such as investment or storage. |
| Dashboards | Excel pages with menu buttons and filters: progress by result and by area in the first tool, one dashboard per theme in the second. |
| Automation | Excel macros and Power Query. In the groups tool, choosing a group number fills in its profile, ready to print. |

```mermaid
flowchart LR
  subgraph T1["Tool 1: activities and results"]
    A["Action plan"] --> B["Progress by result"]
    A --> C["Progress by area"]
    A --> D["Overall progress"]
  end
  subgraph T2["Tool 2: economic interest groups"]
    E[("Databases<br/>one per theme")] --> F["Processing sheets"]
    F --> G["Dashboards by theme"]
    E --> H["Group profiles"]
  end
```

## How the system was built

### 1. Define what the system is for

Four purposes guided the design: steering the project, accounting for results, learning and communicating.

![The four purposes of the monitoring and evaluation system](images/system-purposes.webp)

*The four purposes of the monitoring and evaluation system*

### 2. Split the work between two tools

One tool follows what the project does and achieves. The other follows how the economic interest groups evolve.

## Tool 1: activities and results of the project

### 1. Start from one menu

The menu leads to the action plan, the overall progress, the progress by result and the progress by area.

![Menu of the activity and results monitoring tool](images/activities-menu.webp)

*Menu of the activity and results monitoring tool*

### 2. Record the action plan

Each activity is linked to a project result and an intermediate result, with its status, its target group and its quantities. Filters sort the plan by result, activity, status, category and period.

![Action plan for 2020](images/action-plan.webp)

*Action plan for 2020*

### 3. Follow each result

Each intermediate result has its own page. It compares the target with what has been achieved, counts the men and women reached, and describes the activities carried out.

![Progress of one intermediate result: 110 farmers out of a target of 400](images/result-progress.webp)

*Progress of one intermediate result: 110 farmers out of a target of 400*

### 4. Compare the areas

The same indicators are available for 15 areas, with the overall progress for the quarter.

![Progress for the Erfoud area, first quarter of 2020](images/area-progress.webp)

*Progress for the Erfoud area, first quarter of 2020*

## Tool 2: the economic interest groups

### 1. Organize the tool

A home page gives access to four parts: the user guide, the databases, the analysis and the group profiles. Users move around with buttons, without searching through the sheets.

![Home page of the tool](images/groups-home.webp)

*Home page of the tool*

### 2. Build the databases

Data is separated from its processing and from its display. Each theme, such as investment, has its own database, processing sheet and dashboard.

### 3. Follow the indicators

The overview shows how membership evolves, including the number of cooperatives, farmers and women members, and the positions of responsibility held by women. Filters allow a reading by province.

See the image at the top of this page.

### 4. Monitor date storage

This dashboard locates the cold storage units and compares the quantities stored with their capacity, year by year.

![Date storage dashboard, 2017 to 2020. Names are hidden in the ranking of groups.](images/date-storage-dashboard.webp)

*Date storage dashboard, 2017 to 2020. Names are hidden in the ranking of groups.*

### 5. Produce a profile for each group

Choosing a number fills in a sheet that is ready to print: identity, members, location, date varieties, cold storage and health authorization.

![Group profile. The president’s name, phone number and email are hidden on purpose.](images/group-profile.webp)

*Group profile. The president’s name, phone number and email are hidden on purpose.*

## About the data

This repository is a case study. It has no source code or data files. The Excel files and their data are not shared here. Personal details, and names in the ranking of groups, are hidden in the images. Decorative photos of workers are hidden too.

Most screens shown here are in French.

## Résumé en français

**Développement du dispositif de suivi du projet PAGIE**

Deux outils Excel pour le projet. L’un suit les activités et les résultats, l’autre suit 25 groupements d’intérêt économique dans les oasis.

**Ce que j’ai fait :** J’ai développé le dispositif de suivi dans Excel, avec deux outils. Le premier suit le plan d’action, les activités et les résultats. Le second suit les groupements, avec des bases de données, des tableaux de bord par thème, une fiche par groupement et un guide d’utilisation intégré.

**Résultat :** Le projet peut comparer les objectifs et les réalisations pour chaque résultat attendu et chaque zone. Pour les groupements, six thèmes sont suivis de 2017 à 2020 : présentation, investissement, stockage, commercialisation, ressources humaines et valorisation.

**Comment il a été construit :** Tout est construit dans Excel, avec des macros et Power Query. Chaque thème a sa base de données, sa feuille de traitement et son tableau de bord. Le choix d’un numéro remplit la fiche du groupement, prête à imprimer.

---

More projects: [portfolio](https://mohamedtaarabet.github.io/#projects) · [GitHub profile](https://github.com/mohamedtaarabet)

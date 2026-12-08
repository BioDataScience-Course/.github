# Science des Données Biologiques — UMONS

**Former les biologistes à l'analyse de données reproductible, de la deuxième année de bachelier au master.**

Depuis 2018, le Service d'Écologie numérique de l'Université de Mons (Belgique) enseigne la science des données biologiques avec **R**, **RStudio**, **git/GitHub** et le dialecte **SciViews::R**. L'organisation regroupe les livres en ligne, les tutoriels interactifs, les modèles de projets et les outils de ces cours.

🇬🇧 [English version below](#biological-data-science--umons)

---

## En bref

| | |
|---|---|
| 🎓 **Public** | Étudiants en biologie, de BAB2 à MA2 (cours SDD I à V, dont I, II et III obligatoires), à Mons et à Charleroi |
| 📅 **Depuis** | 2018-2019 (première édition de SDD I) |
| 🧑‍🏫 **Méthode** | Classe inversée, apprentissage hybride, projets d'analyse sur de vraies données biologiques |
| 🧪 **Évaluation** | Continue, sur ordinateur, avec des questionnaires learnr où les étudiants exécutent leur code R |
| 📖 **Licence** | Livres sous [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) |

## Notre approche pédagogique

**Pédagogie active en classe inversée.** Les étudiants découvrent d'abord la matière à distance, dans le livre en ligne. Ils l'appliquent ensuite en séance, en présentiel. Chaque heure consacrée au cours est une heure de travail actif.

**Quatre niveaux d'exercices de difficulté croissante**, chacun associé à un outil :

| Niveau | Objectif | Outil |
|---|---|---|
| I. Découvrir | Exercices rapides et ciblés, intégrés au cours en ligne | [H5P](https://h5p.org), applications [Shiny](https://shiny.posit.co/) |
| II. Appliquer | Tutoriels cadrés | [learnr](https://rstudio.github.io/learnr/) |
| III. Transférer | Projets individuels guidés, sur des données biologiques | Dépôts GitHub |
| IV. Créer | Projets de groupe libres, sur de nouvelles données biologiques | Dépôts GitHub |

**Évaluation continue, sans examen de fin d'année.** Toutes les réponses aux exercices sont collectées et contribuent à la note finale, avec des interrogations régulières en présentiel. Les projets de niveau IV et les interrogations pèsent davantage. Les étudiants suivent leur progression à la fin de chaque module.

Les traces d'apprentissage sont aussi analysées pour améliorer les cours d'année en année.

## Commencer ici

| Ressource | Description |
|---|---|
| 📘 [Science des données biologiques I](https://wp.sciviews.org/sdd-umons/) | Visualisation, remaniement, inférence de base (BAB2) |
| 📗 [Science des données biologiques II](https://wp.sciviews.org/sdd-umons2/) | Modélisation et analyse multivariée (BAB3) |
| 📙 [Science des données biologiques III & IV](https://wp.sciviews.org/sdd-umons3/) | Apprentissage automatique, séries spatio-temporelles (master) |
| 🧩 [BioDataScience1](https://github.com/BioDataScience-Course/BioDataScience1), [2](https://github.com/BioDataScience-Course/BioDataScience2), [3](https://github.com/BioDataScience-Course/BioDataScience3) | Packages R de tutoriels learnr |
| 🎤 [sdd_presentations](https://github.com/BioDataScience-Course/sdd_presentations) | Communications et posters sur notre méthode (Rencontres R, useR!, CFIES…) |
| 🛠️ [sdd-admin](https://github.com/BioDataScience-Course/sdd-admin) | Documentation de la plateforme pédagogique |

## SciViews::R : le dialecte R de nos cours

Nous utilisons **SciViews::R** dans nos cours, un dialecte de R pour la science des données. Il complète R de base et le tidyverse par des fonctions cohérentes, pensées pour l'enseignement et l'analyse de données biologiques. Une seule instruction, `SciViews::R()`, charge l'ensemble.

Le dialecte est développé dans l'organisation [SciViews](https://github.com/SciViews) et distribué sur le [R-universe SciViews](https://sciviews.r-universe.dev/packages), qui propose la version la plus récente des packages. Chaque étape de l'analyse a ses packages :

| Étape | Packages |
|---|---|
| Importer et décrire | [{data.io}](https://sciviews.r-universe.dev/data.io) (formats variés, labels et unités), [{data.trame}](https://sciviews.r-universe.dev/data.trame), [{exploreit}](https://sciviews.r-universe.dev/exploreit) |
| Remanier | [{svTidy}](https://sciviews.r-universe.dev/svTidy), [{svBase}](https://sciviews.r-universe.dev/svBase), [{svFlow}](https://sciviews.r-universe.dev/svFlow) |
| Visualiser et présenter | [{chart}](https://sciviews.r-universe.dev/chart), [{tabularise}](https://sciviews.r-universe.dev/tabularise) |
| Tester et modéliser | [{inferit}](https://sciviews.r-universe.dev/inferit), [{modelit}](https://sciviews.r-universe.dev/modelit) |
| Apprentissage automatique | [{mlearning}](https://sciviews.r-universe.dev/mlearning) |
| Séries spatio-temporelles | [{pastecs}](https://sciviews.r-universe.dev/pastecs) |
| Comprendre l'aide de R | [{helpai}](https://sciviews.r-universe.dev/helpai) (pages d'aide simplifiées et en français grâce à l'IA) |


## LearnIt::R : une plateforme pour enseigner R

Le dispositif pédagogique repose sur **LearnIt::R**, une plateforme pour enseigner R, la statistique et la science des données, développée dans l'organisation [learnitr](https://github.com/learnitr) ([documentation](https://learnitr.github.io/learnitrdoc/)) :

- [{learnitdown}](https://learnitr.github.io/learnitdown/) : des cours en ligne (bookdown) enrichis d'exercices H5P, d'applications Shiny et de tutoriels learnr
- [{learnitgrid}](https://learnitr.github.io/learnitgrid/) : des grilles critériées pour évaluer les projets R sur GitHub
- [{learnitdashboard}](https://github.com/learnitr/learnitdashboard) et [{learnitprogress}](https://github.com/learnitr/learnitprogress) : l'analyse des traces d'apprentissage pour le suivi et l'évaluation des étudiants


## Recherche en pédagogie

Engels G., Grosjean Ph. & Artus F. (2023). *Teaching data science to students in biology using R, RStudio and Learnr: Analysis of three years data.* Foundations of Data Science, 5(2), 266-285. [doi:10.3934/fods.2022022](https://doi.org/10.3934/fods.2022022)
Code et analyses : [teaching_data_science_in_biology](https://github.com/BioDataScience-Course/teaching_data_science_in_biology). Données pseudonymisées sur Zenodo ([2018-2019](https://zenodo.org/record/6420348), [2019-2020](https://zenodo.org/record/6420879), [2020-2021](https://zenodo.org/record/6420917)).

## Réutiliser nos ressources

Nos livres et modèles de projets sont ouverts. Vous enseignez la statistique ou la science des données en biologie ? Réutilisez, adaptez ou contactez-nous pour en discuter : **sdd@sciviews.org**.

**Équipe** : Philippe Grosjean et Guyliann Engels.
Service d'Écologie numérique, Université de Mons, Belgique.

---

# Biological Data Science — UMONS

**Training biologists in reproducible data analysis, from the second bachelor year to the master's degree.**

Since 2018, the Numerical Ecology Department of the University of Mons (Belgium) has been teaching biological data science with **R**, **RStudio**, **git/GitHub** and the **SciViews::R** dialect. This organization hosts the online books, interactive tutorials, project templates and tools used in these courses. Course material is in French.

**At a glance**: five courses (three compulsory) taught on the Mons and Charleroi campuses; active learning in a flipped classroom, with four levels of exercises of increasing difficulty (H5P and Shiny exercises in the online books, learnr tutorials, guided individual projects, open group projects on GitHub); continuous assessment with no final exam, including computer-based learnr quizzes in which students run their R code. The books are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**Start here**: the books ([I](https://wp.sciviews.org/sdd-umons/), [II](https://wp.sciviews.org/sdd-umons2/), [III & IV](https://wp.sciviews.org/sdd-umons3/)), the learnr tutorial packages ([BioDataScience1](https://github.com/BioDataScience-Course/BioDataScience1), [2](https://github.com/BioDataScience-Course/BioDataScience2), [3](https://github.com/BioDataScience-Course/BioDataScience3)), and our talks and posters about the method ([sdd_presentations](https://github.com/BioDataScience-Course/sdd_presentations)).

**SciViews::R**: all course code uses SciViews::R, an R dialect for data science that complements base R and the tidyverse. It is developed in the [SciViews](https://github.com/SciViews) organization and distributed on the [SciViews R-universe](https://sciviews.r-universe.dev/packages), with packages for each step of the analysis: import ({data.io}), wrangling ({svTidy}), charts ({chart}), tables ({tabularise}), inference ({inferit}), modelling ({modelit}), machine learning ({mlearning})…

**LearnIt::R**: the teaching platform — online books with exercises, learnr tutorials, assessment rubrics and learning analytics for student follow-up and assessment — is developed in the [learnitr](https://github.com/learnitr) organization ([documentation](https://learnitr.github.io/learnitrdoc/)).

**Research**: our analysis of three years of student activity data, including the COVID-19 lockdowns, is published in *Foundations of Data Science* (2023, [doi:10.3934/fods.2022022](https://doi.org/10.3934/fods.2022022)). See [teaching_data_science_in_biology](https://github.com/BioDataScience-Course/teaching_data_science_in_biology).

Teaching statistics or data science to biologists? Feel free to reuse our material, or get in touch: **sdd@sciviews.org**.

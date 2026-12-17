# Violet Atlas · An Obsidian knowledge workspace

A dark lilac Obsidian starter vault for personal learning and career notes. The clean vault is named `Example`: begin with empty sections, create your own notes, and watch your activity grow over time.

## What is inside

- **Home** offers section navigation, search, a quick note form, recent notes, a monthly activity calendar, weekly activity bars, and a link to Obsidian's graph view.
- **Languages → English** includes words and phrases, spelling, grammar, speaking, listening, reading, and writing.
- **Programming → Go** includes topics, practice, and resources.
- **Career** includes resumes, vacancies, and vacancy statistics.
- Every final section has a **New note** button and a list of its notes, newest first.
- A vacancy card records its company, URL, current stage, and the first date of each stage. The statistics page counts vacancies by milestone and month.

## Install

1. Download this repository and open its `Example` directory as an Obsidian vault.
2. In **Settings → Community plugins**, turn on community plugins and install **Dataview**. Enable Dataview's JavaScript queries in its settings. The interactive Home and section controls use `dataviewjs`.
3. In **Settings → Appearance → Themes**, install **Border** by Akifyss. Enable the included `Example-Iris` CSS snippet under **Appearance → CSS snippets**.
4. Open `Home.md`. Start from any section or use **New note**.

The Border theme and Dataview are installed through Obsidian's official theme and plugin browsers. This repository includes the custom layout and settings for the vault.

## Daily use

Open a final section and select **New note**. Its folder is already selected. The new note includes a link back to its section. The section list shows newer notes first.

To record practice, open **Home**, select a day on the calendar, and choose a note under **Log a session**. The same note can have sessions on multiple days. Select **Remove session** to undo a mark. Activity is stored in the note's `sessions` property as a list of `YYYY-MM-DD` dates. The monthly figures and weekly bars read from those marks. A newly created note counts in the month it was created.

Open **Career → Vacancies** to create a vacancy card. Change its stage in the vacancy list as you progress. The statistics page counts each vacancy once for each milestone reached. It uses properties such as `vacancy_applied`, `vacancy_interview`, `vacancy_rejected`, and `vacancy_offer`.

## Customize

Edit folder names and the corresponding paths in `Home.md` and the section pages together. `Example/.obsidian/snippets/Example-Iris.css` controls the visual style. The vault starts with empty sections and zero activity.

## Privacy

The template contains no personal notes, account data, Obsidian workspace state, plugin binaries, or local file paths. Review your own notes before publishing a customized copy.

## Screenshots

Captured in Obsidian 1.15.1 using a separate test vault. The distributed `Example` vault remains empty; the sample vacancy and note below exist only in the test copy.

### Home

![Home dashboard](docs/screenshots/home.png)

### Sections

| English | Go |
| --- | --- |
| ![English sections](docs/screenshots/english.png) | ![Go sections](docs/screenshots/go.png) |

### Notes and career tracking

| Notes in a subsection | Vacancy list |
| --- | --- |
| ![Subsection note list](docs/screenshots/notes.png) | ![Vacancy list](docs/screenshots/vacancies.png) |

![Vacancy statistics](docs/screenshots/statistics.png)

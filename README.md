# Kinghorn Information Sources

This repository hosts the **Kinghorn Information Sources** website, maintained by  
Alan Richardson.

The site brings together material on the people, places, industries, natural
history, maps, and everyday life of Kinghorn, using text, photographs, and
archival sources built up over many years.

It is intended as a long-term, independent historical record rather than a
general-purpose blog or wiki.

The site is published using GitHub Pages and is intentionally static and
lightweight, with an emphasis on longevity, clarity, and ease of maintenance.

------------------------------------------------------------

## Website structure

The repository root contains the main HTML pages, with assets organised by
purpose.

kinghorninformationsources.github.io/

index.html  
gallery.html  
kinghorn_history.html  
industryhistory.html  
naturalhistory.html  
maps.html  
documents.html  
Culture.html  

README.md  
kinghorn.css  

js/  
&nbsp;&nbsp;&nbsp;&nbsp;menu.js  
&nbsp;&nbsp;&nbsp;&nbsp;photos-with-names-gallery.js  
&nbsp;&nbsp;&nbsp;&nbsp;people-data.js  
&nbsp;&nbsp;&nbsp;&nbsp;epitaphs-data.js  

photos-with-names/  
&nbsp;&nbsp;&nbsp;&nbsp;full/ &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All full size images in `.jpg` format  
&nbsp;&nbsp;&nbsp;&nbsp;thumbnails/ &nbsp;&nbsp;&nbsp;Generated thumbnails  
&nbsp;&nbsp;&nbsp;&nbsp;people-index.json  

scripts/  
&nbsp;&nbsp;&nbsp;&nbsp;build_people.py  

data/  
&nbsp;&nbsp;&nbsp;&nbsp;photo_names_sorted.ods  
&nbsp;&nbsp;&nbsp;&nbsp;Supporting PDFs  

.venv/ (local Python virtual environment – not committed)

------------------------------------------------------------

## Supporting documents

Many of the supporting documents referenced across the site (primarily PDF files)
are stored directly within the repository’s `data/` directory and are served
locally via GitHub Pages.

This reduces reliance on third-party hosting, ensures long-term link stability,
and keeps primary source material closely coupled to the pages that reference it.

Taken together, these documents form a small, self-contained reference library
intended to complement and extend the narrative content of the site.

------------------------------------------------------------

## Photos with Names – gallery system

The **Photos With Names** gallery is driven entirely by structured data generated
offline. The public-facing site is read-only.

------------------------------------------------------------

## Source of truth

The authoritative source for named photographs is a LibreOffice spreadsheet:

data/photo_names_sorted.ods

This file contains:

- Surname
- Full name
- Photo file name

All gallery data files are generated from this spreadsheet.

------------------------------------------------------------

## Python environment

The Python scripts in this repository require a virtual environment.

### One-time setup (recommended: central venv)

Create a shared virtual environment outside the repository:

```
mkdir -p ~/venvs
python3 -m venv ~/venvs/kinghorn
source ~/venvs/kinghorn/bin/activate
pip install -r requirements.txt
```

The virtual environment is kept outside the repository so build files are not
committed and the site remains purely static.

------------------------------------------------------------

## Using the script

Activate the virtual environment from any directory:

```
source ~/venvs/kinghorn/bin/activate
```

From the repository root (`kinghorninformationsources.github.io`), run:

```
scripts/build_people.py
```

The script will warn if the virtual environment is not active.

------------------------------------------------------------

## Workflow: adding new photos

Follow these steps **in order**.

------------------------------------------------------------

### Step 1 – Add the full-size photo

Copy the image into:

```
photos-with-names/full/
```

File naming rules:

- Include a year where possible (e.g. `School1948.jpg`)
- If multiple photos exist for a year, suffix with a letter  
  `School1948a.jpg`, `School1948b.jpg`
- Use consistent spelling and casing
- Always include the `.jpg` extension

------------------------------------------------------------

### Step 2 – Update the spreadsheet

Edit:

```
data/photo_names_sorted.ods
```

Add **one row per identified person**.

Rules:

- Use the **exact filename**, including `.jpg`
- Multiple people may reference the same photo
- Correct spelling errors here, not later

------------------------------------------------------------

### Step 3 – Build gallery data

Run:

```
scripts/build_people.py
```

This script:

- Reads `photo_names_sorted.ods`
- Generates `js/people-data.js`
- Generates `photos-with-names/people-index.json`
- Creates or updates thumbnails in `photos-with-names/thumbnails/`

These files are **generated automatically**.

**Do not edit them manually.**

------------------------------------------------------------

### Step 4 – Commit and publish

```
git add .
git commit -m "Add new named photos"
git push
```

GitHub Pages updates automatically.

------------------------------------------------------------

## Gallery search behaviour

### Year search (e.g. `1948`)

- Shows all photos for the selected year
- No names shown
- Intended for visual browsing

### Name search (e.g. `Richardson`)

- Shows matching photos
- Caption shows full names only
- No duplicate photo tiles

### Empty search

- Shows all gallery photos
- Caption shows filename (no extension)

------------------------------------------------------------

## Read-only design

The public gallery is intentionally read-only.

All editing and correction happens offline via the spreadsheet and build script.

This approach protects historical accuracy and internal consistency.

------------------------------------------------------------

## War Memorial – epitaphs system

The War Memorial pages link individual names to a shared epitaph display page
(`epitaph.html`). Each name link includes a unique identifier which is used to
load the correct epitaph content.

Epitaph text and related information are stored in:

```
js/epitaphs-data.js
```

This file is maintained manually. New epitaphs, corrections, or additions are
edited directly in the JavaScript file; there is no automated generation step for
this part of the site.

This reflects the small, sensitive nature of the material and allows careful
control over wording and presentation.

------------------------------------------------------------

## Maintenance rules

- Always fix filename or name errors in the spreadsheet first
- Regenerate downstream files after every change
- Never manually edit:
  - `people-data.js`
  - `people-index.json`

------------------------------------------------------------

## Image working files

High-resolution GIMP (`.xcf`) files are retained locally as authoritative working
masters. These preserve editable text layers (names) and annotations so that
identifications and information can be corrected or expanded over time.

Only exported JPEG derivatives are included in this repository.

------------------------------------------------------------

Maintained by  
**Alan Richardson**  
Kinghorn Information Sources

## Ship Yard Model page

`shipyard-model.html` presents the working reconstruction around 1895 and an appeal for further evidence. Links appear on Home and Industrial history. Page-specific styling is in `shipyard-model.css`.

The silent tour is `videos/abden-shipyard-tour.mp4` (H.264 MP4); its poster is `images/abden-shipyard-model.jpg`. English tour notes are in `videos/abden-shipyard-tour-en.vtt`. Replace the video and poster together, and revise the timed notes and written description if the tour changes. A camera path is retained in the Blender project for regenerating the tour.

Historical introduction: Kirkcaldy in 50 Objects, *John Key — Engineer and Shipbuilder*, p. 18, for the two earlier proposed sites; Dorothea Kindley, *The Abden Shipyard*, pp. 2–3, for yard preparation and the first launch. “Third site considered” describes the sequence of these locations rather than a documented formal ranking.

Current tour (17 December 2026): camera `Website tour — full rotation on 1895 map`, frames 1–1600 at 20 fps, 1280×720. One full 360° orbit, fitted closely to actual visible geometry, with the 1895 map working surface enabled. The usual model viewport and reference camera are restored after export. The previous tour is archived in the Abden project, outside this website repository.

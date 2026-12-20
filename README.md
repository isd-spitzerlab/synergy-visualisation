# Dataset Network

**An interactive map of research datasets, so you can quickly see what data exists, find the ones relevant to your work, and take them with you.**

No technical knowledge is needed. 

> **Viewing this on the website?** Click **Graph** at the top to open the interactive map. The instructions below explain how to use it.

![Screenshot of the Dataset Network page with numbered labels](dataset_network_png_annotated.png)

---

## What is this for?

Finding useful data is difficult when it is in the form of lists. This page puts all the datasets on one screen as a "map", so you can:

- **Explore** what data is available (158 datasets at the time of writing).
- **Find datasets that are relevant to your work**, for example only human, single-cell or protein data.
- **Test a hypothesis**: check whether data already exists that could support or challenge an idea, and which datasets it comes from.
- **Train and test models**: collect several datasets of the same kind, for example one set to train on and another to test on.
- **Take a shortlist with you**: export your selection to an Excel file, with links to the public repository (GEO) where the data can be downloaded.

---

## How to read the graph

- **Each circle is one dataset.**
- **Each line joins two datasets that have something in common.** In practice this is mostly a shared **topic keyword** (for example *microglia* or *single-cell*), and sometimes a shared **contributor**. Datasets with many lines are well connected to others.
- **Colour shows the type of data.** The colour key is at the bottom left (label 3).
- **A white outline around a circle** means the dataset is also publicly available on **GEO**, a public data library, so you can download it.

---

## What is on the screen?

| Label | What it is | What it does |
|:---:|---|---|
| **1** | Title and counter | Shows how many datasets are currently visible, for example "158 / 158 datasets shown". The number drops as you filter. |
| **2** | The map | The datasets themselves. Drag to move circles (they stay where you drop them), scroll to zoom, click a circle to read about it. |
| **3** | Colour key | Tells you what each colour means. |
| **4** | View switch | **Datasets** shows one circle per dataset. **Publications** shows one circle per scientific paper. Each paper is drawn as a small ring split into colours to show what kinds of data it contains. |
| **5** | Colour / cluster by | Chooses how circles are coloured and grouped: by **Data type** (broad, such as proteins or genes) or by **Modality** (more detailed, such as single-cell or bulk). |
| **6** | Search box | Type any word, such as a disease, a method or a person's name. Only datasets containing that word stay on the map. |
| **7** | Export to Excel | Saves the datasets you are looking at into an Excel file (see below). |
| **8** | Filter buttons | Click to narrow down the datasets (see the next section). |
---

## How to filter the datasets

The filter buttons sit in the panel on the right, under label 8. Each button shows a number: how many datasets have that label.

**Filter by:**

| Filter | What it means | Examples |
|---|---|---|
| **Data type** | The broad kind of data | Proteomics (proteins), Transcriptomics (gene activity), Genome scale, Experimental assay type |
| **Modality** | A more specific description of how the data was measured | Single-cell, Bulk, Spatial, DIA, Label-free, Phosphoproteomics, and others |
| **Public repository** | Whether the data is also stored in a public library | GEO |
| **Organism** | Which species the data comes from | Homo sapiens (human), Mus musculus (mouse), Rattus norvegicus (rat), Danio rerio (zebrafish), and others |
| **Author** | The researcher who contributed the dataset | Scroll the list to find a name |
| **Topic** | Subjects the dataset is about | Brain, microglia, neurons, Alzheimer, immune, and others |

---

## The meaning of edges and nodes

- **Lines pull datasets together.** Every line acts like a spring that tries to keep its two datasets close.
- **Circles push each other apart.** Every circle repels every other circle, so the datasets spread out and don't pile on top of each other.
- **Colour groups attract a little.** Datasets of the same colour (data type or modality) are gently pulled towards the same area, which is why the pink and yellow circles form two loose regions.

## Try it yourself: a small task

**The question:** *You study T cells in humans and want to explore every transcriptomic dataset available in SYNERGY. How do you find them?* 
How long did it take to find the relevant datasets on the current website (https://seek.synergy-munich.de/) and through the graph?

## Looking at one dataset

- **Click a circle** to open a card with its title, summary, paper it belongs to, data type, species, contributors and topics.
- **Double-click a circle that has a white outline** to open its page on GEO in a new tab, where the data can be downloaded.

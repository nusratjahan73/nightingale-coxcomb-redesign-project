# Redesigning Florence Nightingale's Coxcomb Diagram

The detailed report is available in the **Assignment2_ReportbyNusrat.pdf** file included in this repository.

An interactive redesign of Florence Nightingale's famous coxcomb diagram (1858) using modern Python visualization techniques, built as an individual assignment for **MBAI 5400G: Visualization & Storytelling** at Ontario Tech University.

## Assignment Brief

The task was to redesign a notable historical information graphic using contemporary interactive methods. I chose Nightingale's coxcomb diagram — one of the most well-known historical data visualizations. Its radial structure made it interesting for me to redesign using modern interactive techniques. It also allowed me to explore how changes in visual form affect the way data is understood.

## My Approach

I started by making a draft plan with pen and paper, pointing out what I wanted to do. Then I drew my probable output to picture it before coding. After that, I researched various Python libraries, modules, and resources from Stack Overflow, Reddit, and GitHub before starting implementation in Jupyter Notebook.

## What I Built

I transformed the original static coxcomb diagram into a fully interactive one using **Plotly** and **Dash**:

- **Animated Coxcomb Diagrams** — I built two side-by-side polar bar charts (Before Reform & After Reform) that draw themselves month by month. I used a Dash interval component that runs every small time step — each step reveals one more month, making the diagram look like it is drawing itself.
- **Hover Interaction** — I made it so hovering over any wedge reveals the exact month, cause of death, and death count.
- **Click-to-Compare** — I implemented a clickable function where users click any colored area on the coxcomb to reveal two hidden charts:
  - A **bar chart** on the left that compares the selected month across three years (year before, selected year, year after) to give context around that month.
  - A **trend line chart** on the right showing the full timeline for the selected cause, split into before and after reform. I used a solid line for before and a dashed line for after so the viewer can see the difference clearly.
- **Consistent Design** — For each cause of death, I chose specific colors so the same cause always looks the same in every chart. I also kept the same maximum radius scale for both coxcomb charts so before and after can be compared easily even with bare eyes.
- **Sunburst Diagram** — As a conclusion, I showed a totally different approach using Flourish — a Sunburst diagram to show before and after reform data combined, with dropdown filtering and animation when changing causes.

## How to Run

1. Make sure Python and Jupyter Notebook are installed
2. Install required packages: `plotly`, `dash`, `pandas`
3. Open `app.ipynb` in Jupyter Notebook
4. Run all cells — the interactive dashboard will be generated

## Watch Demo Output
[Click Here](https://drive.google.com/file/d/1XBO3575Sa-MaLKMFXhLLzOOChxCLwxqJ/view)

## Repository Structure

```
├── app.ipynb                          # Main interactive notebook
├── Assignment2_ReportbyNusrat.pdf     # Full report with sketches and rationale
├── data/                              # Crimean War mortality dataset
├── assets/                            # Supporting assets
└── images/                            # Screenshots and sketches
```

## Dataset

I collected the dataset from the professor. Each row represents one month of data from April 1854 to March 1856 during the Crimean War. The dataset shows the number of soldiers in the army and the number of deaths caused by Disease, Wounds, and Other for each month, along with calculated mortality rates per cause.

## Tools I Used

- **Python** (Plotly, Dash, Pandas) — Interactive coxcomb diagrams and comparison charts
- **Flourish** — Sunburst diagram as an alternative visualization
- **Jupyter Notebook** — Development environment

## Key Takeaway

The original coxcomb was a static chart used mainly to convince authorities that sanitation in hospitals needed improvement. In my version, users can explore the data themselves, compare different causes of death, and see patterns over time. Through this redesign, the chart becomes similar to modern interactive graphics that people use today to analyze and understand data. The visualization is not only persuasive but also exploratory.

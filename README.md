# KEGG Pathway Overlap Tool (Group Project)

## Project Overview
This tool was developed as a collaborative group project for **BIOINF 575**. The goal was to build a pipeline that identifies and visualizes overlapping genes across different KEGG disease pathways, helping researchers find common biological mechanisms between seemingly unrelated conditions.

**Status:** Completed Academic Group Project
**Role:** Co-Developer 
**Language** Python

---

## My Contribution: Feature 1 (Upregulated Gene Identification)
I was individually responsible for **Feature 1**, which was designed to answer the critical biological question: **"Which genes are most upregulated in disease pathways?"**

My specific contributions included:
* **Target Identification:** Developed the logic to parse KEGG disease pathway entries and extract the constituent gene lists.
* **Gene Prioritization:** Implemented filtering to identify key genes known to be upregulated or critical drivers in specific pathologies.
* **Data Structuring:** Converted unstructured pathway data into analyzed gene sets, serving as the biological input for the team's downstream overlap and visualization modules.

---

## General Project Functionality

### 1. Upregulated Gene Analysis (Feature 1)
* *Developed by Jared Baas*
* Focuses on the question: *Which genes are most upregulated in disease pathways?*
* Extracts and prioritizes high-impact genes from disease-specific KEGG entries.

### 2. Overlap Analysis
* *Developed by Project Team*
* Calculates the Jaccard index and intersection counts between different disease pathways.
* Identifies genes that appear in multiple disease states.

### 3. Visualization
* *Developed by Project Team*
* Generates heatmaps and network graphs to visualize the strength of pathway overlaps.
* Highlights "hub" genes that connect multiple disease pathways.

---

## Installation & Usage

### Prerequisites
* Python 3.8+
* Jupyter Notebook

### Dependencies
```
    pip install pandas requests matplotlib
```
### How to Run
1.  Clone the repository.
2.  Open the notebook:
```    
    jupyter notebook BIOINF_575_Project.ipynb
```
3.  Run the cells in order. The "Feature 1" section will execute the gene identification logic, which is then passed to the subsequent analysis sections.

## Acknowledgments
* **Course:** BIOINF 575 (University of Michigan)
* **Team Members:** Wanlin Guo, Karen Jin, Kel Spurgeon
* **Data Source:** [KEGG: Kyoto Encyclopedia of Genes and Genomes](https://www.genome.jp/kegg/)

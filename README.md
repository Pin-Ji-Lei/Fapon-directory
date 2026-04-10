# Project Directory Structure Documentation

This directory contains comprehensive maps of various research project folders with their complete directory structures. These files are useful for understanding the organization of data, code, results, and documentation across different research initiatives.

## File Annotations

### 1. `code_folder_map.txt`
**Description**: Contains a detailed directory structure map of the `/home/leipinji/code` directory with annotations for each file and folder.
**Content**: 
- Maps the main code directory with subdirectories for archived scripts, feature selection tools, and project-specific code (POC1_code_review)
- Includes annotations for individual R scripts, Python scripts, and Jupyter notebooks
- Covers utility functions, analysis pipelines, and visualization tools
- Also references other code directories (`/home/leipinji/git_work/Jiyin_scripts` and `/home/leipinji/reference`)

### 2. `CRC_project_folder_map.txt`
**Description**: Directory structure map for the Colorectal Cancer (CRC) research project.
**Content**:
- Maps `/home/leipinji/results/CRC_project` with subdirectories for codes, data, deconvolution, notes, and results
- Data includes biomarkers, clinical information, predictions, and qPCR data
- Results contain DEG (Differentially Expressed Genes) analyses, quality control reports, RT-PCR performance evaluations
- Deconvolution analyses using immunedeconv and MuSiC2 methods
- Tracells analysis from Halpern 2025 study

### 3. `IBD_project_folder_map.txt`
**Description**: Directory structure map for the Inflammatory Bowel Disease (IBD) project.
**Content**:
- Maps `/home/leipinji/results/IBD_project` with codes, functions, output, QC_summary, sample_info, and stool_water_2025_09_26
- Contains analysis notebooks and R Markdown files for IBD studies
- Output includes DEG analyses comparing CRC vs UC (Ulcerative Colitis) in stool samples
- QC summaries with various visualization plots
- Sample information files with clinical data

### 4. `IBD_renji_folder_map.txt`
**Description**: Directory structure map for the IBD Renji project (likely from Renji Hospital).
**Content**:
- Maps `/home/leipinji/results/IBD_renji` with codes, data, notes, ref, and results
- Contains batch1 and batch2 analyses with DEG results for CD (Crohn's Disease) and UC
- Includes quality control reports and PCA visualizations
- Reference files for numts pseudogenes and ribosome proteins/RNAs
- Comparison analyses with Fapon datasets

### 5. `IBD_SHSMU_folder_map.txt`
**Description**: Directory structure map for the IBD SHSMU project (likely from Shanghai Medical University).
**Content**:
- Maps `/home/leipinji/results/IBD_SHSMU` with codes, data, notes, and results
- Contains clinical information and metadata for IBD samples
- Results include DEG analyses for various comparisons: ActIBD vs colitis, IBD vs non-IBD (stool wash and tissue), IBD mild vs moderate
- Quality control results with upset plots and library qualification statistics
- PCA plots for different sample types and symptoms

### 6. `protocol_opt_folder_map.txt`
**Description**: Directory structure map for protocol optimization experiments.
**Content**:
- Maps `/home/leipinji/results/protocol_optimization` with subdirectories for different optimization tests
- `Beads_Conc`: Experiments testing different bead concentrations
- `Binding_buffer`: Testing different binding buffers with RNA-Seq distance correlation analyses
- `DNase`: DNase treatment experiments with quality control summaries
- `QC_threshold`: Quality control threshold optimization with SHAP plots and BFx code

## Directory Structure

```
.
├── code_folder_map.txt
├── CRC_project_folder_map.txt
├── IBD_project_folder_map.txt
├── IBD_renji_folder_map.txt
├── IBD_SHSMU_folder_map.txt
├── protocol_opt_folder_map.txt
└── README.md

0 directories, 7 files
```

## Usage Notes

These directory maps were generated to provide an overview of the research project organization. They can be used to:

1. **Navigate complex project structures** without manually exploring directories
2. **Understand relationships** between different analysis components
3. **Locate specific files** or data types across projects
4. **Document project organization** for collaboration and reproducibility
5. **Identify analysis pipelines** and their intermediate/output files

Each map file contains the complete tree structure of its respective project directory, making it easy to understand the data flow and analysis workflow for each research initiative.

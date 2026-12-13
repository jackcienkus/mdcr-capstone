# MDCR Capstone
This repository contains information and files regarding the MDCR Capstone project.

## Team Members
Yousif Elya - elyayous@msu.edu<br> 
Anthony Kosinski - kosins34@msu.edu<br>
Jack Cienkus - cienkusj@msu.edu<br>
Kayla Kramer - krame154@msu.edu<br>
Renee Watson - watso351@msu.edu

## Install & Usage Instructions
* For detailed setup instructions, please see the [Installation & Usage Guide](docs/INSTALL.md)<br>
* For usage instructions, please see the [Instructions Guide](docs/INSTRUCTIONS.md)

## MDCR Overview
The Michigan Department of Civil Rights (MDCR) is the state agency responsible for investigating and resolving complaints of unlawful discrimination across Michigan.

## Project Overview
This project builds a pipeline that takes contractor workforce data, compares contractor-reported workforce composition with relevant labor-market reference data, and automatically drafts an editable report. The goal is to reduce the manual searching, calculation, and re-entry that goes into each compliance review. 

## Research Questions
- How can MDCR systematically compare contractor workforce composition to labor-market availability
by geography and job category?
- Which statistical comparisons are most useful for flagging potential compliance concerns while minimizing false positives?
- What data-integration workflow can automate the matching of contractor submissions to geography-specific reference datasets?
- Which dashboard views best support triage, documentation, and follow-up decisions for compliance
staff?

## Repository Structure
```
mdcr-capstone/
├── docs/
│   └── INSTRUCTIONS.md              # User instructions for running the program
│   └── INSTALL.md                   # Installation instructions
├── src/
│   ├── InstaTemplatePipeline.spec   # PyInstaller build configuration
│   ├── gui_interface.py             # Graphical user interface
│   ├── pipeline.py                  # Data processing / analysis pipeline
│   └── template-report.docx         # Word template used to generate reports
├── .gitignore                       # Files and folders excluded from version control
├── environment.yml                  # Conda environment definition
├── LICENSE                          # Project license
├── README.md                        # Project overview (this file)
└── requirements.txt                 # Python dependencies (pip)
```

## Final Video
Here is the link to our final video: [MDCR -Final Video](https://youtu.be/6VGQYZx57mA)


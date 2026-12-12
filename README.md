# Global Fine Jewelry Auction Market Analysis

**Lainie Hendricks**  
University of Washington  
HCDE 410: Human Data Interaction | Fall 2026

## Project Overview

This project examines geographic specialization in the high-end jewelry auction market using Sotheby's and Christie's transaction data from 2014–2023.

The analysis covers 42,445 sold lots, approximately $8.94 billion in recorded transaction value, six auction cities, and seven gemstone categories.

Using descriptive statistics, location quotients, and data visualizations, this project compares gemstone composition, geographic specialization, and changes in specialization over time.

## Research Questions

**Main Research Question:** Which gemstones are overrepresented in major global high-end jewelry auction markets, and do specialization patterns differ when measured by transaction volume versus transaction value?

### Supporting Research Questions

1. How does gemstone composition differ across auction markets by transaction volume and value?
2. Which gemstones are overrepresented in each market, and how do volume-based and value-based specialization patterns differ?
3. How did selected specialization patterns change from 2014–2023?

## Key Findings

- White diamonds accounted for the largest share of transaction volume in all six auction cities.
- Colored diamonds accounted for the largest share of transaction value in Geneva and Hong Kong.
- Hong Kong demonstrated strong specialization in jadeite, with a volume-based location quotient of 4.82 and a value-based location quotient of 3.11.
- Paris and London demonstrated strong value-based specialization in pearls, with location quotients of 4.38 and 2.43, respectively.
- Hong Kong's jadeite specialization remained consistently above the combined-market baseline throughout the ten-year period.
- Specialization patterns differed depending on whether transaction volume or transaction value was measured.

These findings describe recorded auction-market specialization rather than direct measures of local consumer preferences.

## Repository Contents

| File | Description |
|---|---|
| [project_proposal.ipynb](project_proposal.ipynb) | A4 preliminary project proposal and A5 project plan, including research questions, background, methodology, and draft discussion. |
| [final_project_analysis.ipynb](final_project_analysis.ipynb) | A7 final research report, including data cleaning, validation, analysis, visualizations, findings, discussion, and references. |
| README.md | Project overview, dataset information, and reproducibility instructions. |
| [LICENSE](LICENSE) | MIT License for original project code. |
| .gitignore | Prevents local data and unnecessary files from being tracked in the public repository. |

## Data Source

Wang, Y., & Chen, J. (2025). *Global Spatiotemporal Distribution Dataset of Jewelry Auction from Sotheby's and Christie's (2014–2023).* Global Change Research Data Publishing & Repository.

Dataset DOI: https://doi.org/10.3974/geodb.2025.12.07.V1

### Dataset Coverage

**Auction cities:**

- Hong Kong
- Geneva
- New York
- London
- Paris
- Dubai

**Gemstone categories:**

- White diamonds
- Colored diamonds
- Emeralds
- Rubies
- Sapphires
- Jadeite
- Pearls

The dataset contains annual transaction volume, transaction value, and average transaction price aggregated by year, city, and gemstone category.

### Data Access and Usage Restrictions

According to the data sharing policy documented in Table 1 of Wang and Chen's accompanying research paper (2026), redistribution is:

subject to written permission from the GCdataPR Editorial Office and the issuance of a Data redistribution license

The publisher permits free access and use with appropriate citation. Its policy also establishes restrictions on incorporating original data records into new datasets.

Full policy: https://doi.org/10.3974/dp.policy.2014.05

To respect these restrictions, the original dataset has been removed from current repository tracking and is excluded using .gitignore. Users must obtain the dataset directly from its publisher.

This project publishes analytical code, derived summary results, visualizations, and written interpretations. The MIT License applies to the original project code and does not override the dataset publisher's usage or redistribution restrictions.

## Methodology

The analysis was conducted in Python using pandas, NumPy, and matplotlib.

The analytical process includes:

1. Loading, cleaning, and validating the dataset.
2. Evaluating coverage across cities, years, and gemstone categories.
3. Converting monetary values into USD.
4. Aggregating transaction volume and value by city and gemstone category.
5. Comparing gemstone composition using transaction shares.
6. Calculating volume-based and value-based location quotients.
7. Comparing differences between specialization measures.
8. Examining selected annual specialization patterns.

Location quotients measure the relative representation of a gemstone category within an individual city compared with its representation across all six auction cities combined.

## Reproducibility

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- matplotlib
- openpyxl

Install the required Python libraries using:

```bash
pip install pandas numpy matplotlib openpyxl
```

### Instructions

1. Clone this repository:

```bash
git clone https://github.com/lainiehendricks/hcde-410-final.git
cd hcde-410-final
```

2. Download the original dataset from:

   https://doi.org/10.3974/geodb.2025.12.07.V1

3. Extract the downloaded archive.

4. Create a directory named `data` within the project folder.

5. Place `GlobalJewelryAuctionResults2014-2023.xlsx` inside the `data` directory.

The local project directory should have the following structure:

```text
hcde-410-final/
├── data/
│   └── GlobalJewelryAuctionResults2014-2023.xlsx
├── project_proposal.ipynb
├── final_project_analysis.ipynb
├── README.md
├── LICENSE
└── .gitignore
```

6. Open `final_project_analysis.ipynb` in JupyterLab or Jupyter Notebook.

7. Restart the kernel and run all cells from top to bottom to reproduce the analysis, tables, and visualizations.

The local `data/` directory is excluded from the public GitHub repository.

## Limitations and Ethical Considerations

The dataset represents recorded transactions from Sotheby's and Christie's rather than the entire jewelry market. Individual gemstone characteristics, buyer demographics, and buyer locations are unavailable.

Data coverage is uneven, with 344 of 420 possible year-city-category combinations represented. Smaller markets, particularly Dubai, should be interpreted cautiously.

Missing combinations are not automatically treated as zero transactions. Annual trends are considered exploratory, and the analysis does not establish causal relationships or statistical significance.

Auction locations should not be interpreted as direct representations of local cultural or consumer preferences.

Additional discussion of representation bias, data provenance, stakeholder values, transparency, and responsible interpretation is included in the final research report.

## License

Original project code is licensed under the [MIT License](LICENSE).

The original dataset remains subject to its publisher's separate usage and redistribution restrictions.

## AI Acknowledgment

ChatGPT was used to assist with research question development, identification of related research, analytical methodology, Python code development and troubleshooting, visualization improvements, interpretation, and written documentation.

I reviewed and revised AI-generated suggestions and am responsible for the final analysis, interpretations, and conclusions.

## Acknowledgments

Thank you to the HCDE 410 instructional team and classmates for their feedback throughout the development of this project.
# Iowa County Resources Directory

A free, open index of publicly available civic, emergency, health, and demographic information across all **99 counties in Iowa**.

## About This Project

This repository brings together public datasets by Iowa county so residents, researchers, planners, and community members can explore local resources in one place without paywalls or account requirements. Rather than creating new primary data, this project indexes and organizes information already published by public agencies and reference sources—pairing department and facility counts with 2024 city and county population estimates and municipal population shares.

The site is built as a static web application hosted on **GitHub Pages**, reading directly from CSV and GeoJSON files in the repository.

https://cyclonesrecovery.github.io/Iowa.County.Resources/

## What's Indexed

* **Demographics & Population Shares**: 2024 city and county population estimates (`IACityCountyPopulation2024.csv`) and county FIPS reference codes (`IACountyFIPS.csv`) to calculate each municipality's share of total county population.
* **Emergency & Public Safety Services**: Fire departments (`FireDeptsByCounty.csv`), EMS agencies (`EMSByCounty.csv`), and law enforcement agencies (`LEAgenciesByCounty.csv`).
* **Health & Treatment Infrastructure**: County public health departments (`IACountyHealthDepts.csv`), hospitals (`IAHospitalsByCounty.csv`), and treatment facilities (`IATreatmentFacilities.csv`).
* **Geographic Boundaries**: County (`County.geojson`), municipal limit (`City_Limit_Boundaries_for_the_State_of_Iowa.geojson`), and township (`Political_Township.geojson`) boundary files.
* **Source Attribution**: Reference links for underlying datasets in `DataSources.csv`.

## Legal Disclaimer & Data Notice

**Informational Purposes Only**  
The Iowa County Directory and all accompanying datasets, maps, and visualizations are provided strictly for general informational, educational, and research purposes. Nothing on this website or in this repository constitutes legal, financial, medical, public health, or emergency-planning advice.

**No Government Affiliation or Endorsement**  
This is an independent project and is not affiliated with, endorsed by, or maintained by the State of Iowa, any Iowa county or municipal government, the Iowa Department of Health and Human Services, the U.S. Census Bureau, or any law enforcement, fire, or emergency medical agency.

**Data Accuracy, Completeness & Currency ("As-Is")**  
All figures—including 2024 municipal and county population estimates, emergency service and healthcare facility counts, 2025 opioid settlement balances and expenditures, and geographic boundary files—are compiled from publicly available sources as listed in `data/DataSources.csv`. Data is provided **"as is"** without warranties of any kind, express or implied. Public datasets may contain reporting lags, omissions, geocoding approximations, or transcription/processing discrepancies. Always verify critical figures directly with the originating agency or official government records before making operational, policy, or financial decisions.

**Not for Emergency Dispatch or Navigation**  
Facility locations, agency counts, and boundary maps must **not** be used for emergency response, 911 dispatch, routing, or life-safety decision-making. In an emergency, dial **911**.

**Limitation of Liability & External Links**  
To the fullest extent permitted by law, the project maintainers assume no responsibility or liability for any errors, omissions, or losses arising from the use of, or reliance upon, this website, its code, or its underlying datasets. Links to external third-party or government websites are provided for convenience and source attribution only and do not imply endorsement or guarantee the accuracy of external content.

## Public Data Sources

All underlying records come from publicly available sources listed in data/DataSources.csv, including:

    Hospitals: Iowa Department of Health and Human Services (HHS)

    EMS Agencies: Iowa Department of Public Health / AMANDA Portal

    Fire Departments: Data.iowa.gov (Dataset 1294)

    Law Enforcement Agencies: NACJD / ICPSR

    Treatment Facilities: SAMHSA National Directory

    City & County Population: Data.iowa.gov (Dataset 705, 2024 estimates)

    County Health Departments: NACCHO Local Health Department Directory

    PSAPS & FIPS Codes: FCC / U.S. Department of Transportation reference datasets

Notes & Accuracy

Because this directory aggregates existing public files, coverage, naming conventions, and reporting dates depend on each underlying source. Some datasets include out-of-state or unmapped entries (such as non-Iowa EMS rows or multi-county split cities marked (pt.)), which are filtered or handled carefully when aggregating county-level totals.
Contributing & Feedback

Spot a missing department, outdated link, or CSV formatting issue? Feel free to open an issue or submit a pull request with updated public source details. HTML, JavaScript, and content created with assistance from Microsoft Copilot, Claude (Anthropic), and Gemini (Google), December 2026.

## Repository Structure

```text
├── index.html                                         # Statewide overview, search, map, and 99-county directory
├── county.html                                        # Individual county breakdown and municipal population shares
├── County.geojson                                     # Iowa county boundary geometry
├── Political_Township.geojson                         # Iowa political township geometry
├── css/
│   └── styles.css                                     # Site styling
├── js/
│   ├── index.js                                       # Loads datasets for the main directory and map
│   └── county.js                                      # Computes county metrics, agency lists, and city pop. %
└── data/
    ├── City_Limit_Boundaries_for_the_State_of_Iowa.geojson
    ├── DataSources.csv
    ├── EMSByCounty.csv
    ├── FireDeptsByCounty.csv
    ├── IACityCountyPopulation2024.csv
    ├── IACountyFIPS.csv
    ├── IACountyHealthDepts.csv
    ├── IAHospitalsByCounty.csv
    ├── IATreatmentFacilities.csv
    └── LEAgenciesByCounty.csv


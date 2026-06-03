# US Government & Public Data — MCP Server Catalog

**211+ Model Context Protocol (MCP) servers** giving AI agents direct, structured access to authoritative US government and public data — SEC EDGAR, FRED, FDA, Census, BLS, EIA, EPA, CMS, NIH, and more.

> Works with **Claude Desktop, Claude Code, Cursor, and any MCP client.** Most require **no API key**. Free to try; pay-per-result at scale.

## Why this catalog is different

Other tools ship one monolithic "do-everything" server. This catalog is the opposite: **granular, single-purpose MCP servers** — one per dataset (`fda-recalls`, `eia-petroleum`, `cms-inpatient`, …). For an AI agent that means **fewer tokens, cleaner tool selection, and fewer errors** — pick exactly the data you need, nothing else.

- 🎯 **Granular & MCP-native** — purpose-built per source, not a giant wrapper
- 🔑 **No API key** for most sources (public endpoints)
- 📊 **Structured JSON** + computed trend stats, ready for agents
- ⚡ **Batch or live MCP server** mode

## Catalog (211 servers)

### Economy & Finance

| Server | What it does |
|---|---|
| [`bea-economic-mcp`](https://apify.com/andrew_avina/bea-economic-mcp) | BEA Economic Intelligence MCP — GDP & Personal Income by State |
| [`bls-atus-mcp`](https://apify.com/andrew_avina/bls-atus-mcp) | BLS ATUS MCP — American Time Use Survey Data by Activity, Gende |
| [`bls-bds-mcp`](https://apify.com/andrew_avina/bls-bds-mcp) | Census BFS MCP — Business Applications & Formation Statistics |
| [`bls-cpi-mcp`](https://apify.com/andrew_avina/bls-cpi-mcp) | BLS CPI MCP — Consumer Price Index by Category |
| [`bls-economic-mcp`](https://apify.com/andrew_avina/bls-economic-mcp) | BLS Economic Indicators MCP Server |
| [`bls-import-export-mcp`](https://apify.com/andrew_avina/bls-import-export-mcp) | BLS Import/Export Price MCP — Trade Price Indexes by Commodity  |
| [`bls-jolts-mcp`](https://apify.com/andrew_avina/bls-jolts-mcp) | BLS JOLTS MCP — Job Openings, Hires & Separations |
| [`bls-ppi-mcp`](https://apify.com/andrew_avina/bls-ppi-mcp) | BLS PPI MCP — Producer Price Index by Commodity |
| [`bls-productivity-mcp`](https://apify.com/andrew_avina/bls-productivity-mcp) | BLS Productivity MCP — Labor Productivity & Unit Labor Costs by |
| [`bls-qcew-mcp`](https://apify.com/andrew_avina/bls-qcew-mcp) | BLS QCEW MCP — Quarterly Employment & Wages by Industry |
| [`cftc-cot-mcp`](https://apify.com/andrew_avina/cftc-cot-mcp) | CFTC COT MCP — Commitments of Traders Large Trader Positions by |
| [`cftc-data-mcp`](https://apify.com/andrew_avina/cftc-data-mcp) | CFTC Commitments of Traders Intelligence MCP — COT Report Data |
| [`edgar-fulltext-mcp`](https://apify.com/andrew_avina/edgar-fulltext-mcp) | SEC EDGAR Full-Text Search MCP — 35M+ Filings |
| [`fdic-banks-mcp`](https://apify.com/andrew_avina/fdic-banks-mcp) | FDIC Bank Intelligence MCP |
| [`fdic-failures-mcp`](https://apify.com/andrew_avina/fdic-failures-mcp) | FDIC Bank Failures MCP — Failed Bank History with Assets, Depos |
| [`fhfa-housing-mcp`](https://apify.com/andrew_avina/fhfa-housing-mcp) | FHFA House Price Index MCP — HPI & Mortgage Market Data |
| [`finra-brokercheck-mcp`](https://apify.com/andrew_avina/finra-brokercheck-mcp) | FINRA BrokerCheck Intelligence MCP — Broker & Firm Registration |
| [`fred-economic-mcp`](https://apify.com/andrew_avina/fred-economic-mcp) | FRED Economic Intelligence MCP — 30+ Fed Reserve Indicators |
| [`prop-firm-intel-mcp`](https://apify.com/andrew_avina/prop-firm-intel-mcp) | Prop Firm Intelligence MCP Server |
| [`sec-13f-mcp`](https://apify.com/andrew_avina/sec-13f-mcp) | SEC 13F Holdings MCP — Institutional Investor Positions |
| [`sec-edgar-mcp`](https://apify.com/andrew_avina/sec-edgar-mcp) | SEC EDGAR Financial Intelligence MCP Server |
| [`sec-enforcement-mcp`](https://apify.com/andrew_avina/sec-enforcement-mcp) | SEC Enforcement Actions MCP — EDGAR Litigation & Administrative |
| [`sec-insider-mcp`](https://apify.com/andrew_avina/sec-insider-mcp) | SEC Insider Trading MCP — Form 4 Filings & Transactions |
| [`sec-xbrl-mcp`](https://apify.com/andrew_avina/sec-xbrl-mcp) | SEC XBRL Financial Facts MCP |
| [`treasury-dts-mcp`](https://apify.com/andrew_avina/treasury-dts-mcp) | Treasury DTS MCP — Daily Treasury Statement Cash Flows |
| [`treasury-fiscal-mcp`](https://apify.com/andrew_avina/treasury-fiscal-mcp) | Treasury FiscalData MCP |

### Health & Medicine

| Server | What it does |
|---|---|
| [`cdc-chronic-disease-mcp`](https://apify.com/andrew_avina/cdc-chronic-disease-mcp) | CDC Chronic Disease MCP — State-Level Diabetes, Obesity & Cardi |
| [`cdc-places-mcp`](https://apify.com/andrew_avina/cdc-places-mcp) | CDC PLACES Health Intelligence MCP |
| [`cdc-svi-mcp`](https://apify.com/andrew_avina/cdc-svi-mcp) | CDC SVI MCP — Social Vulnerability Index by County & State via  |
| [`cdc-vaccination-mcp`](https://apify.com/andrew_avina/cdc-vaccination-mcp) | CDC Vaccination MCP — Childhood & Flu Vaccination Coverage by S |
| [`clinicaltrials-intelligence-mcp`](https://apify.com/andrew_avina/clinicaltrials-intelligence-mcp) | ClinicalTrials Intelligence MCP — 450K+ Studies |
| [`cms-ambulatory-mcp`](https://apify.com/andrew_avina/cms-ambulatory-mcp) | CMS Ambulatory MCP — Ambulatory Surgical Center Quality Ratings |
| [`cms-cost-report-mcp`](https://apify.com/andrew_avina/cms-cost-report-mcp) | CMS Cost Report MCP — Hospital Financial & Utilization Data |
| [`cms-dialysis-mcp`](https://apify.com/andrew_avina/cms-dialysis-mcp) | CMS Dialysis MCP — Dialysis Facility Quality Ratings & Outcomes |
| [`cms-hha-mcp`](https://apify.com/andrew_avina/cms-hha-mcp) | CMS Home Health Agency MCP — Quality Ratings & Care Outcome Met |
| [`cms-hospice-mcp`](https://apify.com/andrew_avina/cms-hospice-mcp) | CMS Hospice MCP — Hospice Care Provider Quality & Coverage Data |
| [`cms-hospital-compare-mcp`](https://apify.com/andrew_avina/cms-hospital-compare-mcp) | CMS Hospital Compare MCP — Quality Ratings & Safety |
| [`cms-inpatient-mcp`](https://apify.com/andrew_avina/cms-inpatient-mcp) | CMS Inpatient MCP — Medicare Inpatient DRG Charges & Payments b |
| [`cms-lab-mcp`](https://apify.com/andrew_avina/cms-lab-mcp) | CMS Lab MCP — CLIA Certified Clinical Laboratory Data by State  |
| [`cms-medicare-mcp`](https://apify.com/andrew_avina/cms-medicare-mcp) | CMS Medicare Quality MCP |
| [`cms-npi-registry-mcp`](https://apify.com/andrew_avina/cms-npi-registry-mcp) | CMS NPI Registry MCP — Healthcare Provider Lookup by Name, Spec |
| [`cms-nursing-home-mcp`](https://apify.com/andrew_avina/cms-nursing-home-mcp) | CMS Nursing Home MCP — Quality Ratings & Staffing Metrics by St |
| [`cms-outpatient-mcp`](https://apify.com/andrew_avina/cms-outpatient-mcp) | CMS Outpatient MCP — Medicare Outpatient Hospital Services & Pa |
| [`cms-partd-mcp`](https://apify.com/andrew_avina/cms-partd-mcp) | CMS Medicare Part D MCP — Drug Spending & Prescriber Data |
| [`cms-physician-mcp`](https://apify.com/andrew_avina/cms-physician-mcp) | CMS NPI Physician Intelligence MCP |
| [`fda-510k-mcp`](https://apify.com/andrew_avina/fda-510k-mcp) | FDA 510(k) MCP — Medical Device Premarket Clearance Search via  |
| [`fda-clinical-trials-mcp`](https://apify.com/andrew_avina/fda-clinical-trials-mcp) | FDA Drug Applications MCP — NDA/ANDA/BLA Drug Approval Pipeline |
| [`fda-device-mcp`](https://apify.com/andrew_avina/fda-device-mcp) | FDA Medical Device Intelligence MCP |
| [`fda-drug-labels-mcp`](https://apify.com/andrew_avina/fda-drug-labels-mcp) | FDA Drug Labels Intelligence MCP |
| [`fda-faers-mcp`](https://apify.com/andrew_avina/fda-faers-mcp) | FDA FAERS MCP — Drug Adverse Event Reports Database |
| [`fda-food-mcp`](https://apify.com/andrew_avina/fda-food-mcp) | FDA Food MCP — Food Safety Enforcement Recalls & Adverse Events |
| [`fda-ndc-mcp`](https://apify.com/andrew_avina/fda-ndc-mcp) | FDA NDC MCP — National Drug Code Directory Lookup |
| [`fda-recalls-mcp`](https://apify.com/andrew_avina/fda-recalls-mcp) | FDA Recalls Intelligence MCP — Product Recall & Enforcement Dat |
| [`hhs-acl-mcp`](https://apify.com/andrew_avina/hhs-acl-mcp) | HHS ACL MCP — Administration for Community Living Aging & Disab |
| [`hhs-child-welfare-mcp`](https://apify.com/andrew_avina/hhs-child-welfare-mcp) | HHS Child Welfare MCP — AFCARS Foster Care & Adoption Statistic |
| [`hhs-healthdata-mcp`](https://apify.com/andrew_avina/hhs-healthdata-mcp) | HHS HealthData.gov MCP — Federal Health Dataset Search |
| [`hhs-healthit-mcp`](https://apify.com/andrew_avina/hhs-healthit-mcp) | ONC Health IT MCP — EHR Adoption & Interoperability Data by Sta |
| [`hhs-open-payments-mcp`](https://apify.com/andrew_avina/hhs-open-payments-mcp) | HHS Open Payments Intelligence MCP — CMS Drug & Device $ |
| [`hhs-opioids-mcp`](https://apify.com/andrew_avina/hhs-opioids-mcp) | HHS Opioids MCP — Opioid Overdose Deaths & Treatment Statistics |
| [`hhs-substance-abuse-mcp`](https://apify.com/andrew_avina/hhs-substance-abuse-mcp) | SAMHSA Substance Abuse MCP — NSDUH Drug & Alcohol Use Statistic |
| [`nih-reporter-mcp`](https://apify.com/andrew_avina/nih-reporter-mcp) | NIH Reporter Intelligence MCP — $45B Federal Research |
| [`openfda-intelligence-mcp`](https://apify.com/andrew_avina/openfda-intelligence-mcp) | OpenFDA Intelligence MCP Server |
| [`pubchem-mcp`](https://apify.com/andrew_avina/pubchem-mcp) | PubChem Chemical Data MCP — NIH Compound Properties, Safety & I |

### Energy

| Server | What it does |
|---|---|
| [`eia-coal-mcp`](https://apify.com/andrew_avina/eia-coal-mcp) | EIA Coal Production MCP — US Coal Output, Prices & Employment b |
| [`eia-electricity-mcp`](https://apify.com/andrew_avina/eia-electricity-mcp) | EIA Electricity MCP — Electricity Generation, Capacity & Retail |
| [`eia-energy-mcp`](https://apify.com/andrew_avina/eia-energy-mcp) | EIA Energy Intelligence MCP — Electricity, Oil & Gas Data |
| [`eia-natural-gas-mcp`](https://apify.com/andrew_avina/eia-natural-gas-mcp) | EIA Natural Gas MCP — Production, Consumption & Price Data via  |
| [`eia-petroleum-mcp`](https://apify.com/andrew_avina/eia-petroleum-mcp) | EIA Petroleum MCP — Weekly Oil & Gas Prices and Stocks |

### Environment

| Server | What it does |
|---|---|
| [`air-quality-mcp`](https://apify.com/andrew_avina/air-quality-mcp) | Air Quality Intelligence MCP |
| [`epa-aqs-mcp`](https://apify.com/andrew_avina/epa-aqs-mcp) | EPA AQS Air Quality MCP — Daily AQI & Pollutant Monitor Data |
| [`epa-brownfields-mcp`](https://apify.com/andrew_avina/epa-brownfields-mcp) | EPA Brownfields MCP — Brownfields Assessment, Cleanup & Redevel |
| [`epa-drinking-water-mcp`](https://apify.com/andrew_avina/epa-drinking-water-mcp) | EPA Drinking Water MCP — SDWA Violations & Enforcement Data by  |
| [`epa-echo-mcp`](https://apify.com/andrew_avina/epa-echo-mcp) | EPA ECHO Compliance MCP — Facility Violations & Fines |
| [`epa-frs-mcp`](https://apify.com/andrew_avina/epa-frs-mcp) | EPA FRS MCP — Facility Registry Service Environmental Site Data |
| [`epa-ghg-mcp`](https://apify.com/andrew_avina/epa-ghg-mcp) | EPA GHG Emissions MCP — Facility Greenhouse Gas Reports |
| [`epa-intelligence-mcp`](https://apify.com/andrew_avina/epa-intelligence-mcp) | EPA Enforcement Intelligence MCP — ECHO Database |
| [`epa-rcra-mcp`](https://apify.com/andrew_avina/epa-rcra-mcp) | EPA RCRA MCP — Hazardous Waste Handler Registry & Violations by |
| [`epa-superfund-mcp`](https://apify.com/andrew_avina/epa-superfund-mcp) | EPA Superfund MCP — CERCLIS NPL Contaminated Site Data by State |
| [`epa-toxics-mcp`](https://apify.com/andrew_avina/epa-toxics-mcp) | EPA Toxics Release Inventory MCP |
| [`epa-water-quality-mcp`](https://apify.com/andrew_avina/epa-water-quality-mcp) | EPA Water Quality MCP — Safe Drinking Water Violations & Compli |
| [`fws-species-mcp`](https://apify.com/andrew_avina/fws-species-mcp) | FWS Endangered Species Intelligence MCP |
| [`noaa-climate-mcp`](https://apify.com/andrew_avina/noaa-climate-mcp) | NOAA Climate Data Intelligence MCP |
| [`noaa-climate-normals-mcp`](https://apify.com/andrew_avina/noaa-climate-normals-mcp) | NOAA Climate Normals MCP — Station Climate Averages & Normals v |
| [`noaa-tides-mcp`](https://apify.com/andrew_avina/noaa-tides-mcp) | NOAA Tides MCP — Water Level Observations & Tide Predictions vi |
| [`noaa-weather-mcp`](https://apify.com/andrew_avina/noaa-weather-mcp) | NOAA Weather MCP |

### Labor & Workforce

| Server | What it does |
|---|---|
| [`dol-apprenticeship-mcp`](https://apify.com/andrew_avina/dol-apprenticeship-mcp) | DOL Apprenticeship MCP — Registered Apprenticeship Program Spon |
| [`dol-msha-mcp`](https://apify.com/andrew_avina/dol-msha-mcp) | MSHA Mine Safety MCP — Mine Inspections, Violations & Accident  |
| [`dol-oes-mcp`](https://apify.com/andrew_avina/dol-oes-mcp) | BLS OES Wages MCP — Occupational Employment & Salary Data |
| [`dol-oflc-mcp`](https://apify.com/andrew_avina/dol-oflc-mcp) | DOL OFLC MCP — H-2A/H-2B Foreign Labor Certification Disclosure |
| [`dol-wage-mcp`](https://apify.com/andrew_avina/dol-wage-mcp) | DOL Wage & Hour Enforcement Intelligence MCP — WHD Violations |
| [`dol-whd-mcp`](https://apify.com/andrew_avina/dol-whd-mcp) | DOL WHD MCP — Wage & Hour Division FLSA Violations & Back Wages |

### Transportation

| Server | What it does |
|---|---|
| [`dot-bts-mcp`](https://apify.com/andrew_avina/dot-bts-mcp) | DOT BTS Transportation MCP — Airline On-Time & Traffic Stats |
| [`dot-fmcsa-mcp`](https://apify.com/andrew_avina/dot-fmcsa-mcp) | FMCSA Motor Carrier Safety MCP |
| [`dot-pipeline-incidents-mcp`](https://apify.com/andrew_avina/dot-pipeline-incidents-mcp) | DOT Pipeline Incidents MCP — PHMSA Pipeline Accidents & Safety  |
| [`dot-transit-mcp`](https://apify.com/andrew_avina/dot-transit-mcp) | DOT Transit Intelligence MCP |
| [`faa-aircraft-mcp`](https://apify.com/andrew_avina/faa-aircraft-mcp) | FAA Aircraft Registry Intelligence MCP |
| [`phmsa-pipeline-mcp`](https://apify.com/andrew_avina/phmsa-pipeline-mcp) | PHMSA Pipeline Safety MCP — Incident & Hazardous Materials Data |

### Justice & Public Safety

| Server | What it does |
|---|---|
| [`atf-firearms-mcp`](https://apify.com/andrew_avina/atf-firearms-mcp) | ATF Firearms Trace MCP — Federal Firearms Trace Data by State & |
| [`bjs-arrests-mcp`](https://apify.com/andrew_avina/bjs-arrests-mcp) | BJS Arrests MCP — FBI UCR Arrest Statistics by Offense Type & D |
| [`cisa-kev-mcp`](https://apify.com/andrew_avina/cisa-kev-mcp) | CISA KEV Intelligence MCP |
| [`cpsc-recalls-mcp`](https://apify.com/andrew_avina/cpsc-recalls-mcp) | CPSC Recalls MCP — Consumer Product Safety Commission Recall Da |
| [`doj-bjs-mcp`](https://apify.com/andrew_avina/doj-bjs-mcp) | DOJ BJS MCP — Bureau of Justice Statistics Prison Population &  |
| [`doj-cde-mcp`](https://apify.com/andrew_avina/doj-cde-mcp) | DOJ Crime Data Explorer MCP — FBI Crime Statistics by State |
| [`fbi-crime-mcp`](https://apify.com/andrew_avina/fbi-crime-mcp) | FBI Crime Data Intelligence MCP |
| [`fbi-nibrs-mcp`](https://apify.com/andrew_avina/fbi-nibrs-mcp) | FBI NIBRS MCP — Crime Data Explorer Offense Statistics by State |

### Government & Politics

| Server | What it does |
|---|---|
| [`congress-mcp`](https://apify.com/andrew_avina/congress-mcp) | Congress Intelligence MCP |
| [`data-gov-mcp`](https://apify.com/andrew_avina/data-gov-mcp) | Data.gov MCP — U.S. Government Open Data Catalog Search via CKA |
| [`doge-gov-mcp`](https://apify.com/andrew_avina/doge-gov-mcp) | DOGE Government Savings Intelligence MCP |
| [`fec-intelligence-mcp`](https://apify.com/andrew_avina/fec-intelligence-mcp) | FEC Campaign Finance Intelligence MCP |
| [`federal-register-mcp`](https://apify.com/andrew_avina/federal-register-mcp) | Federal Register: Rules, Proposed Rules, Exec Orders |
| [`govinfo-mcp`](https://apify.com/andrew_avina/govinfo-mcp) | GovInfo MCP — Federal Document & Legislation Search via GPO Gov |

### Contracts, Grants & Procurement

| Server | What it does |
|---|---|
| [`federal-contracts-mcp`](https://apify.com/andrew_avina/federal-contracts-mcp) | Federal Contracts Intelligence: SAM.gov, NAICS, FPDS |
| [`grants-mcp`](https://apify.com/andrew_avina/grants-mcp) | Federal Grants: 10,000+ Active Grants.gov Opportunities |
| [`gsa-per-diem-mcp`](https://apify.com/andrew_avina/gsa-per-diem-mcp) | GSA Per Diem Rates Intelligence MCP |
| [`sam-gov-mcp`](https://apify.com/andrew_avina/sam-gov-mcp) | SAM.gov Federal Contractor Registry MCP — Entity & Exclusions |
| [`sbir-intelligence-mcp`](https://apify.com/andrew_avina/sbir-intelligence-mcp) | SBIR/STTR: 4,400+ Federal R&D Grants by Agency & Phase |

### Patents & Innovation

| Server | What it does |
|---|---|
| [`crossref-mcp`](https://apify.com/andrew_avina/crossref-mcp) | Crossref Academic Papers MCP — DOI Search & Citation Metadata |
| [`nasa-neo-mcp`](https://apify.com/andrew_avina/nasa-neo-mcp) | NASA NEO MCP — Near Earth Object & Asteroid Close Approach Data |
| [`nasa-tech-transfer-mcp`](https://apify.com/andrew_avina/nasa-tech-transfer-mcp) | NASA Technology Transfer MCP — 2,000+ Patented Technologies |
| [`patentsview-mcp`](https://apify.com/andrew_avina/patentsview-mcp) | PatentsView: 12M+ USPTO Patents, Assignees, Prior Art |
| [`uspto-trademark-mcp`](https://apify.com/andrew_avina/uspto-trademark-mcp) | USPTO Trademark Intelligence MCP |

### Demographics & Census

| Server | What it does |
|---|---|
| [`census-acs-mcp`](https://apify.com/andrew_avina/census-acs-mcp) | Census ACS MCP — Demographics & Income by Geography |
| [`census-building-permits-mcp`](https://apify.com/andrew_avina/census-building-permits-mcp) | Census Building Permits MCP — New Residential Construction |
| [`census-business-mcp`](https://apify.com/andrew_avina/census-business-mcp) | Census Business Patterns MCP — CBP Employer Stats |
| [`census-geocoder-mcp`](https://apify.com/andrew_avina/census-geocoder-mcp) | Census Geocoder Intelligence MCP |
| [`census-housing-mcp`](https://apify.com/andrew_avina/census-housing-mcp) | Census Housing MCP — Homeownership, Vacancy & Affordability Sta |
| [`census-intltrade-mcp`](https://apify.com/andrew_avina/census-intltrade-mcp) | Census International Trade MCP — US Exports & Imports by HS Cod |
| [`census-mcp`](https://apify.com/andrew_avina/census-mcp) | US Census Bureau Intelligence MCP — ACS Demographics |
| [`census-nonemployer-mcp`](https://apify.com/andrew_avina/census-nonemployer-mcp) | Census Nonemployer MCP — Nonemployer Statistics: Freelancers &  |
| [`census-pop-mcp`](https://apify.com/andrew_avina/census-pop-mcp) | Census Population Estimates MCP — Annual State & County Pop |
| [`census-saipe-mcp`](https://apify.com/andrew_avina/census-saipe-mcp) | Census SAIPE MCP — Small Area Income & Poverty Estimates |
| [`census-surname-mcp`](https://apify.com/andrew_avina/census-surname-mcp) | Census Surname MCP — Last Name Demographics & Race Estimates vi |
| [`census-zbp-mcp`](https://apify.com/andrew_avina/census-zbp-mcp) | Census ZBP MCP — ZIP Code Business Patterns: Establishments & E |
| [`college-scorecard-mcp`](https://apify.com/andrew_avina/college-scorecard-mcp) | College Scorecard Intelligence MCP |

### Communications & Media

| Server | What it does |
|---|---|
| [`fcc-broadband-mcp`](https://apify.com/andrew_avina/fcc-broadband-mcp) | FCC Broadband Intelligence MCP |
| [`fcc-complaints-mcp`](https://apify.com/andrew_avina/fcc-complaints-mcp) | FCC Complaints MCP — Consumer Complaint Data by Type, Carrier & |
| [`fcc-media-mcp`](https://apify.com/andrew_avina/fcc-media-mcp) | FCC Media Intelligence MCP |

### Housing, Disaster & Real Estate

| Server | What it does |
|---|---|
| [`fema-nfip-mcp`](https://apify.com/andrew_avina/fema-nfip-mcp) | FEMA NFIP MCP — National Flood Insurance Program Policy & Claim |
| [`hud-housing-mcp`](https://apify.com/andrew_avina/hud-housing-mcp) | HUD Housing Intelligence MCP — Fair Market Rents & FHA Limits |
| [`hud-public-housing-mcp`](https://apify.com/andrew_avina/hud-public-housing-mcp) | HUD Public Housing MCP — Public Housing Authority Inventory & D |
| [`mortgage-rate-intelligence-mcp`](https://apify.com/andrew_avina/mortgage-rate-intelligence-mcp) | Live Mortgage Rates + Housing Affordability Index (FRED) |
| [`neighborhood-intelligence-mcp`](https://apify.com/andrew_avina/neighborhood-intelligence-mcp) | Neighborhood Intel by ZIP: Crime, Walk Score, Rent |
| [`openfema-mcp`](https://apify.com/andrew_avina/openfema-mcp) | OpenFEMA Disaster Intelligence MCP |
| [`property-tax-intelligence-mcp`](https://apify.com/andrew_avina/property-tax-intelligence-mcp) | Property Tax: 50-State Rates, Exemptions, Appeal Rates |
| [`real-estate-intelligence-mcp`](https://apify.com/andrew_avina/real-estate-intelligence-mcp) | Real Estate Investment Analyzer — Deal Score, Cap Rate & NOI |
| [`rentcast-market-mcp`](https://apify.com/andrew_avina/rentcast-market-mcp) | Rental Market Intelligence: LTR Rents, Vacancy by ZIP |
| [`str-market-intelligence-mcp`](https://apify.com/andrew_avina/str-market-intelligence-mcp) | STR Market Intelligence: Airbnb Yield, Occupancy Score |

### Sanctions & Compliance

| Server | What it does |
|---|---|
| [`ofac-sanctions-mcp`](https://apify.com/andrew_avina/ofac-sanctions-mcp) | OFAC Sanctions Intelligence MCP |

### Other Federal Data

| Server | What it does |
|---|---|
| [`cfpb-hmda-mcp`](https://apify.com/andrew_avina/cfpb-hmda-mcp) | CFPB HMDA Mortgage MCP — Home Loan & Applicant Data |
| [`cfpb-mcp`](https://apify.com/andrew_avina/cfpb-mcp) | CFPB Consumer Complaint Intelligence MCP — 5M+ Complaints |
| [`ftc-cases-mcp`](https://apify.com/andrew_avina/ftc-cases-mcp) | FTC Enforcement Cases Intelligence MCP |
| [`fueleconomy-mcp`](https://apify.com/andrew_avina/fueleconomy-mcp) | DOE Fuel Economy MCP — Vehicle MPG & CO2 Data by Make/Model |
| [`hrsa-health-centers-mcp`](https://apify.com/andrew_avina/hrsa-health-centers-mcp) | HRSA Health Centers MCP — Federally Qualified Health Centers by |
| [`hrsa-shortage-areas-mcp`](https://apify.com/andrew_avina/hrsa-shortage-areas-mcp) | HRSA Shortage Areas MCP — Health Professional Shortage Areas &  |
| [`hud-chas-mcp`](https://apify.com/andrew_avina/hud-chas-mcp) | HUD CHAS MCP — Housing Affordability & Cost Burden Data by Stat |
| [`hud-fmr-mcp`](https://apify.com/andrew_avina/hud-fmr-mcp) | HUD Fair Market Rents MCP — Rental Housing Cost Data |
| [`hud-homelessness-mcp`](https://apify.com/andrew_avina/hud-homelessness-mcp) | HUD Homelessness MCP — Point-in-Time Homeless Count & Housing I |
| [`imf-data-mcp`](https://apify.com/andrew_avina/imf-data-mcp) | IMF Economic Intelligence MCP |
| [`irs-exempt-mcp`](https://apify.com/andrew_avina/irs-exempt-mcp) | IRS Tax-Exempt Intelligence MCP |
| [`irs-soi-mcp`](https://apify.com/andrew_avina/irs-soi-mcp) | IRS SOI MCP — Statistics of Income Individual Return Data by St |
| [`ita-trade-mcp`](https://apify.com/andrew_avina/ita-trade-mcp) | ITA International Trade Intelligence MCP |
| [`medicaid-mcp`](https://apify.com/andrew_avina/medicaid-mcp) | CMS Medicaid MCP — State Enrollment & CHIP Data |
| [`nara-catalog-mcp`](https://apify.com/andrew_avina/nara-catalog-mcp) | NARA Catalog MCP — National Archives Record & Document Search b |
| [`nces-schools-mcp`](https://apify.com/andrew_avina/nces-schools-mcp) | NCES Schools MCP — US Public School Directory, Enrollment & Dem |
| [`nchs-mortality-mcp`](https://apify.com/andrew_avina/nchs-mortality-mcp) | CDC NCHS Mortality MCP — Leading Causes of Death by State & Yea |
| [`ncua-credit-unions-mcp`](https://apify.com/andrew_avina/ncua-credit-unions-mcp) | NCUA Credit Union Intelligence MCP |
| [`nhtsa-fatality-mcp`](https://apify.com/andrew_avina/nhtsa-fatality-mcp) | NHTSA Fatality MCP — Road Traffic Fatality Analysis (FARS) by S |
| [`nhtsa-safety-mcp`](https://apify.com/andrew_avina/nhtsa-safety-mcp) | NHTSA Vehicle Safety Intelligence MCP — Recalls & Ratings |
| [`nlm-pubmed-mcp`](https://apify.com/andrew_avina/nlm-pubmed-mcp) | NLM PubMed MCP — Biomedical Literature Search via NCBI E-Utilit |
| [`nlm-rxnorm-mcp`](https://apify.com/andrew_avina/nlm-rxnorm-mcp) | NLM RxNorm MCP — Drug Name Lookup & Normalization via NCBI RxNa |
| [`nlrb-mcp`](https://apify.com/andrew_avina/nlrb-mcp) | NLRB Labor Relations Intelligence MCP |
| [`nps-parks-mcp`](https://apify.com/andrew_avina/nps-parks-mcp) | NPS National Parks Intelligence MCP |
| [`nrel-afdc-mcp`](https://apify.com/andrew_avina/nrel-afdc-mcp) | NREL AFDC MCP — Alternative Fuel & EV Charging Station Locator  |
| [`nrel-energy-mcp`](https://apify.com/andrew_avina/nrel-energy-mcp) | NREL Renewable Energy Intelligence MCP |
| [`nsf-awards-mcp`](https://apify.com/andrew_avina/nsf-awards-mcp) | NSF Grant Awards Intelligence MCP |
| [`ntsb-aviation-mcp`](https://apify.com/andrew_avina/ntsb-aviation-mcp) | NTSB Aviation Accident MCP — Crash & Incident Database |
| [`nvd-cve-mcp`](https://apify.com/andrew_avina/nvd-cve-mcp) | NVD CVE MCP — NIST National Vulnerability Database CVE Search & |
| [`oecd-stats-mcp`](https://apify.com/andrew_avina/oecd-stats-mcp) | OECD Statistics Intelligence MCP — GDP, Unemployment & CPI for  |
| [`oig-exclusions-mcp`](https://apify.com/andrew_avina/oig-exclusions-mcp) | HHS OIG Exclusions Intelligence MCP |
| [`omb-budget-mcp`](https://apify.com/andrew_avina/omb-budget-mcp) | OMB Budget MCP — Federal Budget by Agency, Function & Account v |
| [`open-payments-detail-mcp`](https://apify.com/andrew_avina/open-payments-detail-mcp) | CMS Open Payments Detail MCP — Physician Industry Payment Recor |
| [`opm-federal-pay-mcp`](https://apify.com/andrew_avina/opm-federal-pay-mcp) | OPM FedScope Pay MCP — Federal Employee Salaries by Agency & Gr |
| [`osha-intelligence-mcp`](https://apify.com/andrew_avina/osha-intelligence-mcp) | OSHA Enforcement Intelligence MCP — 6M+ Inspection Records |
| [`pacer-intelligence-mcp`](https://apify.com/andrew_avina/pacer-intelligence-mcp) | PACER Court Records Intelligence MCP — 1B+ Federal Cases |
| [`pbgc-pensions-mcp`](https://apify.com/andrew_avina/pbgc-pensions-mcp) | PBGC Pension Insurance MCP — Insured Pension Plan Data by Emplo |
| [`propublica-nonprofit-mcp`](https://apify.com/andrew_avina/propublica-nonprofit-mcp) | ProPublica Nonprofit Explorer MCP |
| [`regulations-gov-mcp`](https://apify.com/andrew_avina/regulations-gov-mcp) | Regulations.gov Intelligence MCP |
| [`samhsa-treatment-mcp`](https://apify.com/andrew_avina/samhsa-treatment-mcp) | SAMHSA Treatment MCP — Substance Abuse & Mental Health Treatmen |
| [`sba-loans-mcp`](https://apify.com/andrew_avina/sba-loans-mcp) | SBA Loan Intelligence MCP |
| [`ssa-disability-mcp`](https://apify.com/andrew_avina/ssa-disability-mcp) | SSA Disability MCP — DI & SSI Beneficiary Statistics by State & |
| [`state-dept-travel-mcp`](https://apify.com/andrew_avina/state-dept-travel-mcp) | State Dept Travel MCP — Country Travel Advisories & Safety Leve |
| [`urban-education-mcp`](https://apify.com/andrew_avina/urban-education-mcp) | Urban Institute Education MCP — NCES K-12 School & District Dat |
| [`usajobs-mcp`](https://apify.com/andrew_avina/usajobs-mcp) | USAJobs MCP — Federal Government Job Listings & Vacancy Search  |
| [`usaspending-mcp`](https://apify.com/andrew_avina/usaspending-mcp) | USASpending Federal Awards MCP |
| [`uscis-intelligence-mcp`](https://apify.com/andrew_avina/uscis-intelligence-mcp) | USCIS Immigration Processing Times MCP — H-1B & Visa Data |
| [`usda-ers-mcp`](https://apify.com/andrew_avina/usda-ers-mcp) | USDA ERS Economic MCP — Food Prices & Farm Income Data |
| [`usda-farmers-market-mcp`](https://apify.com/andrew_avina/usda-farmers-market-mcp) | USDA Farmers Market MCP — Local Food Market Locator by ZIP Code |
| [`usda-fas-mcp`](https://apify.com/andrew_avina/usda-fas-mcp) | USDA FAS MCP — Foreign Agricultural Service Trade Data: Exports |
| [`usda-fooddata-mcp`](https://apify.com/andrew_avina/usda-fooddata-mcp) | USDA FoodData Central MCP |
| [`usda-nass-mcp`](https://apify.com/andrew_avina/usda-nass-mcp) | USDA NASS Test |
| [`usda-organic-mcp`](https://apify.com/andrew_avina/usda-organic-mcp) | USDA Organic MCP — National Organic Program Certified Operation |
| [`usgs-earthquake-mcp`](https://apify.com/andrew_avina/usgs-earthquake-mcp) | USGS Earthquake Intelligence MCP |
| [`usgs-minerals-mcp`](https://apify.com/andrew_avina/usgs-minerals-mcp) | USGS Minerals MCP — Critical Mineral Deposits & Mining Sites vi |
| [`usgs-water-mcp`](https://apify.com/andrew_avina/usgs-water-mcp) | USGS Water Resources Intelligence MCP |
| [`usitc-intelligence-mcp`](https://apify.com/andrew_avina/usitc-intelligence-mcp) | USITC Trade Remedy Intelligence MCP — Section 337 & Trade |
| [`usitc-trade-mcp`](https://apify.com/andrew_avina/usitc-trade-mcp) | USITC Trade MCP — U.S. Import & Export Statistics by Commodity  |
| [`va-benefits-mcp`](https://apify.com/andrew_avina/va-benefits-mcp) | VA Benefits MCP — Veteran Disability Compensation & Benefits St |
| [`va-facilities-mcp`](https://apify.com/andrew_avina/va-facilities-mcp) | VA Medical Facilities Intelligence MCP |
| [`who-gho-mcp`](https://apify.com/andrew_avina/who-gho-mcp) | WHO Global Health Observatory MCP |
| [`wildfire-incidents-mcp`](https://apify.com/andrew_avina/wildfire-incidents-mcp) | Wildfire Incidents MCP — NIFC WFIGS Fire & Containment Data |
| [`worldbank-intelligence-mcp`](https://apify.com/andrew_avina/worldbank-intelligence-mcp) | World Bank Intelligence MCP — 17K Development Indicators |

## Quick start (Claude Desktop)

```json
{
  "mcpServers": {
    "gov-data": {
      "command": "npx",
      "args": ["apify-actor-mcp", "--actor-id", "andrew_avina/fred-economic-mcp", "--token", "apify_api_YOURTOKEN"]
    }
  }
}
```

Browse the full live catalog on the **[Apify Store profile](https://apify.com/andrew_avina)**.

---
*Data sourced from official US government public endpoints. For educational and research use; verify all figures independently.*

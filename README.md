PATIENT DEMOGRAPHIC ANALYSIS

This project belongs to the Healthcare Analytics domain.In this project, I analysed a dataset of 974 patients living in Massachusetts, USA.

 Domain

Healthcare – Patient Demographic Analysis
This project focuses on analyzing patient information to understand the demographic distribution of patients based on different categories.

 Dataset Details

Dataset Name: Patients Dataset
Domain: Healthcare
Number of Records: 974 patients
Original Format: CSV
Data set Link: https://mavenanalytics.io/data-playground

Important Dataset Columns

ID – Unique patient identification number.
Birthdate – Patient's date of birth.
Deathdate – Patient's date of death, if available.
Gender – Male or Female.
Race and Ethnicity – Patient background details.
Marital – Marital status.
City and County – Patient location.
ZIP – Postal code.
Latitude and Longitude – Location coordinates.

Some additional columns were created during data preprocessing, such as Full Name, Age, Age Group, and Status.

 Tools Used

Microsoft Excel: Used for data cleaning and preprocessing.
Microsoft Power BI: Used for data visualization and dashboard creation.

 Steps Followed to Complete the Project

Step 1: Data Collection
Collected the patient dataset in CSV format and opened it in Microsoft Excel for preprocessing.
Step 2: Data Preprocessing Using Excel
The following cleaning steps were performed:
Removing Duplicates: Checked duplicate records using the patient ID. No duplicate IDs were found.
Handling Missing Values:
Deathdate – Kept blank because it represents patients without a recorded death date.
Suffix – Removed the column.
Maiden – Filled missing values with "No Maiden Name".
Marital – Filled missing values with "Unknown".
ZIP – Filled missing values with "Unknown".
Standardizing Formats: Used Trim and Proper Case to maintain consistent formatting in Race, Ethnicity, City, and County columns.
Creating Calculated Fields: Added new columns such as Full Name, Age, Age Group, and Status using Excel formulas.
Filtering and Sorting: Sorted the data based on Age Group and Status.
Step 3: Importing Data into Power BI
Imported the cleaned Excel dataset into Power BI and checked the columns and data types before creating visualizations.
Step 4: Creating the Dashboard

Created different charts and visualizations to understand patient information.

The dashboard contains three pages:

1. Analysis Page
Total Patients
Alive Patients
Deceased Patients
Average Age
Gender distribution
Age group distribution
Patient distribution by city
Patient status analysis

2. Demographics Page
Patient distribution by Race
Ethnicity analysis
Marital status distribution
Patient location map
County-wise and gender-wise analysis

3. City Details Page
Patient details based on city
Age and gender information
Alive patient count
Deceased patient count
Mortality percentage

 Making the Dashboard Interactive

The following features were used to make the dashboard interactive-
Slicers: Used Gender, Age Group, County, and Status to filter the dashboard based on selected values.
Visual Interactions: Selecting a chart or category helps filter or highlight related information in other visuals.
Page Navigation: Buttons help users move between different dashboard pages.
Drill-through: Allows users to move from summary information to detailed information about a selected city or county.


 Key Insights from the Dashboard

After analyzing the patient data, the following insights were identified-
Total Patients: The dataset contains 974 patient records.
Patient Status: 820 patients (84.2%) are alive, while 154 (15.8%) are deceased.
Age Distribution: Most patients (630) belong to the 65+ age group.
Average Age: The average patient age is approximately 73 years.
Gender Distribution: Male patients (494) and female patients (480) are almost equally distributed.
Race Distribution: White patients form the largest group, with 680 records.
Ethnicity: Most patients (783) belong to the Nonhispanic category.
Location: Boston has the highest number of patients, with 541 records.
Patient Status by Age: The 65+ age group has the highest number of deceased patients (133).

Overall Observation
The analysis shows that most records belong to older patients aged 65 and above. Boston has the highest patient concentration, and the number of male and female patients is almost equal.
These insights help us understand the patient distribution based on age, gender, race, ethnicity, location, and status.

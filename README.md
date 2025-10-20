**Project Title**: Data Cleaning and Preprocessing – No-show Appointments Dataset

Overview:
The project cleans and preprocesses the “No-show Appointments” dataset from Kaggle, which contains records of medical appointments in Brazil. The aim is to prepare the dataset for analysis and modeling by fixing invalid data, removing duplicates, converting data types, and standardizing formats.

Dataset Details:

Source: Kaggle (No-show Appointments dataset)

Rows: 110,527

Columns: 14

License: CC BY-NC-SA 4.0

Main Columns:
PatientId, AppointmentID, Gender, ScheduledDay, AppointmentDay, Age, Neighbourhood, Scholarship, Hypertension, Diabetes, Alcoholism, Handcap, SMS_received, No_show

Cleaning Steps Performed:

Removed invalid records (e.g., age = -1).

Dropped duplicates to ensure data uniqueness.

Renamed columns — corrected “Hipertension” to “Hypertension”, and “No-show” to “No_show”.

Standardized text — converted text fields (like gender, neighbourhood) to lowercase and stripped extra spaces.

Formatted dates — converted date columns into proper datetime format (dd-mm-yyyy).

Converted IDs to string type for better integrity.

Changed binary columns (scholarship, hypertension, diabetes, alcoholism, handcap, sms_received) to categorical type.

Validated dataset — confirmed no null values or duplicates remain.

Final Output Summary:

Clean dataset with 110,526 rows and 14 columns

No missing or duplicate values

Optimized data types (categorical, datetime, string)

Dataset ready for EDA and predictive modeling

Key Insights:

Majority of patients are female.

Most frequent neighbourhood: Jardim Camburi.

Common appointment day: 2016-06-06.

Dataset fully standardized and consistent.

Author: Nikita Singh (Data Analyst | Aspiring Data Scientist)
LinkedIn: linkedin.com/in/nikita-singh-5ba737380

# Exercise 0

### 1. Connect to FHIR Server
* Initial test to make sure attendees can connect without issue

### 2. Introduce basic FHIR query format
* Basic discussion on the general format queries will take throughout the exercises

### 3 & 4 Processing response as JSON
* Take a look at FHIR resource
* FHIR Resources have a basic level of human readability in raw form

---

# Exercise 2

### Graphs of Interest
- Demographics
  - Gender, Race, Ethnicity,
- Most frequent diagnoses
- Age at diagnosis
- Overall Survival

Note: the KF Graphs are basede on the entire KF population, but we'll be focusing on specific sub-cohorts.

*Remember to turn off truncate for github!*

### 1. Demographics
- 1.1 Get N Patients
  - Extract Gender
  - Extensions
    - Extract Race and Ethnicity
- 1.2 Patients with given Condition
  - Patients with given Condition
  - Chaining & Reverse Chaining
- 1.3 Patients within a given Research Study
  - Chaining & Reverse Chaining

### 2. Most Frequeny Diagnoses
- 2.1 Get N Conditions
  - `_count`
  - DataTypes - CodeableConcept, Coding, code
  - Extracting human readable description from codes
-2.2 Patients in a Research Study
  - include and revInclude (with chaining)

### 3. Age at Diagnosis
- 3.0
  - How DOB is recorded in KF
- 3.1 Diagnosis of a particular Condition
  - primitive extensions
- 3.2 Patients in the Research Study
  - chaining & include

### 4. Overall Survival
- 4.1 Patients in the Research Study
  - How KF reports death
  - biggest chain and include yet
  - lifelines survival study

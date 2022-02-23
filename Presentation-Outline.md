# Exercise 0

### 1. Connect to FHIR Server
- Initial test to make sure attendees can connect without issue

### 2. Introduce basic FHIR query format
- Basic discussion on the general format queries will take throughout the exercises

### 3 & 4 Processing response as JSON
- Take a look at FHIR resource
- FHIR Resources have a basic level of human readability in raw form

---

# Exercise 1

### Environment Configuration
- What each library is for

### Querying the Server
- Capabilities Interaction & Capability Statement
  - Supported Resources
  - Interactions supported by Resource
  - Searches supported by Resource

### FHIR Resources
- Resources in FHIR spec vs Resources defined by an IG

### FHIR Profiles and Data Types
- FHIR resources defined by Structure Definitions
- IGs further constrain base FHIR resources for a specific application
- FHIR resources are composed of FHIR Data Type elements

### Querying the Server
- Types of FHIR queries
- How to read the FHIR query cheat sheet
- Query for patients
- FHIR Pagination
- FHIR `_count`
- Basic dataframe and descriptive statistics

### FHIR Resources and Data Frames
- DataFrames are suited for 2-dimensional data structures and tabular data. FHIR resources vary widely and are deeply nested
  - Works well for top level primitive data types
  - Complex data types can be broken out with `json_normalization`
  - arrays of primitives or complex data types require more processing
  - Pre or post process data frames based on needs
    - Only need a small subset of data? pre-process. Need most of the resource? post-process?

### Patient Demographics
- Frequency (%) of each gender
- Frequency (%) of each martialstatus
- Cross tabulation between text and coding used
  - the code for single can represent both never married and single
- Age distribution of patients

### Querying for Resources
- Check capability statement to see if MedicationRequest is supported
- Get MedicationRequests for specific patient
  - Look at single medication request
- For the purpose of this exercise lets look for a specific opioid (tramadol)
- FHIR Terminology
  - `$lookup` for additional details
- RxNorm API for further dtails
  - Brand Name, Drug Schedule
- Relationship to other terminology system through RxNorm
  - MED-RT (what it may treat), ATC (drug classification)
  - `apply` a `get_atc_class` method
- Open FDA API
  - There are lots of APIs out there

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

---

# Exercise 3

### 1. Query all active prescriptions
- Get MedicationRequests and save resources to list
- Convert to DataFrame with `json_normalize`

### 2. Understand RxNorm Drug-Drug Interaction API
- Read API docs
- Identify elements in the FHIR MedicationRequest resource that we need
- Test out the API with a couple combinations

### 3. Construct a list of drugs per patient
- Extract RxNorm codes from a list of MedicationRequest Resources
  - Turn that into a method
- Apply that method to our dataframe and only keep `subject.reference`, `status` and `rxcode`
- Make sure all the Medications are active
- Mention that more complex analysiswould take things like dispense date into account
- Create a list of RxNorm codes per patient

### 4. Determine each patient's drug interactions
- Create method for checking if a drug interaction is present
- Apply that method to our DataFrame
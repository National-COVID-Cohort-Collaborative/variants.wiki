Welcome to the N3C Viral Variants wiki! Follow the steps on this page to participate in viral variant linkage within N3C. 

### Overview
To augment EHR data within N3C for greater analytic context, your organization may submit viral variant summary data to the N3C Data Enclave, in addition to the regular EHR data you send today. There are three main steps in this process:
* **Viral variant summary data sent to N3C Data Enclave**: your organization or your sequencing lab will send viral variant summary data (e.g., “Delta variant”) in the appropriate table(s) to the N3C Data Enclave, either in your existing payload, or as a separate, summary-only payload. You will send the summary data along with the appropriate N3C Pseudo ID. 
* **Viral variant sequence data sent to NCBI Repository**: your sequencing lab will send viral variant sequence data to the NCBI Repository, along with your site’s local ID. 
* **Crosswalk between Local ID, NCBI Accession ID, and N3C Pseudo ID sent to Linkage Honest Broker**: NCBI will send a crosswalk between your site’s submitted local ID and the NCBI-generated Accession ID back to you. Use this crosswalk and your own crosswalk between the local ID and the N3C Pseudo ID to generate a third crosswalk between the Local ID, NCBI Accession ID, and the N3C Pseudo ID. Send this crosswalk to the Linkage Honest Broker with the required metadata. 

### Step 1. Evaluate your existing sequencing process to determine the workflow your site will use
Depending on your sequencing process, you will use a different process to implement viral variant data with N3C. Answer the following questions:

**1. For which patients are you sending viral variant data?**
* a. We are sending viral variant data for all tested patients, including ones that aren’t a part of our N3C COVID cohort. Choose this option if your sequencing lab performs sequencing for patients that aren’t seen at your organization (e.g., for your entire state or region). 
* b. We are sending viral variant data only for patients who are in our N3C COVID cohort. 

**2. Who will send viral variant summary data to the N3C Data Enclave?**
* a. Someone at our organization will send the summary data. Choose this option if your sequencing lab is internal/in-house and you receive back the summary data from the sequencing lab.
* b. The sequencing lab will send the summary data. Choose this option if your organization doesn’t receive back summary data from the sequencing lab. 

**3. How will you send viral variant summary data to the N3C Data Enclave?** 
* a. We will always send it as its own, separate transaction, separate from the rest of our EHR data payload. This should be the choice for all organizations whose external sequencing lab is sending summary data, or for organizations sending viral variant data for all tested patients.
* b. We will always send it with the rest of our EHR data payload. 
* c. We will send a backfill of summary data as its own separate transaction, and ongoing submissions will be sent with the rest of our EHR data payload. 

### Step 2. Generate tokens for tested patients and send to the LHB
_If your organization is sending viral variant data only for patients in your N3C COVID cohort (Question 1, Answer B), you should have already generated tokens and sent them to the LHB as part of your N3C PPRL participation._

* Follow the steps in **Part 1 of the Datavant / Regenstrief Site Engagement Packet** to generate Datavant tokens for tested patients who are not in the N3C COVID cohort. Assign an N3C Pseudo ID to these patients as normal. The Site Engagement Packet can be viewed at [datavant.com/n3c](https://datavant.com/n3c). If you don't have access and require it, contact [n3csupport@datavant.com](mailto:n3csupport@datavant.com). 
* Follow the steps in **Part 2 of the Datavant / Regenstrief Site Engagement Packet** to send the tokens to the Linkage Honest Broker. 

### Step 3. Send biospecimens to lab for sequencing
_All organizations must complete this step._

Your sequencing lab should produce both a summary data output and a complete sequencing data output (to be sent to NCBI). 

* Create a crosswalk between the Local ID for each sample and the patient’s N3C Pseudo ID. 
* Send the biospecimen to the lab for sequencing. If your sequencing lab will submit the viral variant summary data to the N3C Data Enclave (Question 2, Answer B), send the crosswalk between the Local ID and the N3C Pseudo ID to the lab as well. 

### Step 4. Send sequence data to NCBI
_All organizations must complete this step._

After the specimen is sequenced, the sequencing lab should [send the sequence data to the NCBI Repository](https://submit.ncbi.nlm.nih.gov/) along with the Local ID for the specimen. 

### Step 5. Send viral variant summary data to the N3C Data Enclave 
_All organizations must complete this step. The party that sends the summary data will depend on your answer to Question 2 above. The format of the transaction will depend on your answer to Question 3 above._

* Send viral variant summary data to N3C, along with the patient’s assigned N3C Pseudo ID, to the N3C Data Enclave. 
    * **You may send the summary in whatever format your lab provides.** Please send a data dictionary (e.g., column definitions) with your submission so the N3C Data Enclave team knows how to map the data correctly. 
* Sending party: 
    * If your organization is sending the summary data to N3C (Question 2, Answer A), use the crosswalk created in Step 2 to associate the Local ID with the correct N3C Pseudo ID. 
    * If your sequencing lab is sending the summary data to N3C (Question 2, Answer B), the lab should use the crosswalk you sent in Step 2 with the specimen to associate the summary data with the correct N3C Pseudo ID.  
* Transaction format: 
    * Send the summary data as its own separate transaction. You may choose this option if you are submitting a backfill of data (Question 3, Answer C) or if you are submitting data for patients who are not in the N3C COVID cohort (Question 1, Answer A). 
    * Send the summary data as part of your regular N3C EHR payload. You may choose this option for ongoing data submissions (Question 3, Answer C), or if your tested patients will always be in the N3C COVID cohort (Question 1, Answer B). 

### Step 6. Send local ID and Accession ID crosswalk and metadata to the Linkage Honest Broker
_All organizations must complete this step._ 

After submitting the sequence to NCBI, NCBI will generate a public Accession ID for each sequence. They will send back a crosswalk between the Local ID submitted with the sequence and the public Accession ID. The party that receives this crosswalk (e.g., the health system or the sequencing lab) depends on your account settings with NCBI. 

* Use the crosswalk between the Local ID and the Accession ID that NCBI sends back, along with the crosswalk between the Local ID and N3C Pseudo ID created in Step 2, to create a crosswalk between the Local ID, the Accession ID, and the N3C Pseudo ID. Refer to the [Crosswalk example](https://github.com/National-COVID-Cohort-Collaborative/variants/blob/0143ddc7c0cb3357611ddec737e8f98b17f22b5e/EXAMPLE_N3C_20211215_CROSSWALK.csv) for a sample .csv file.

For example: 

| Local ID  | Accession ID | N3C Pseudo ID |
| ------------- | ------------- | ------------- |
| 503928499  | U12345  | 89813356  |


* Create a metadata file, saved as a .csv file, for the crosswalk according to these specifications. Refer to the [Metadata example](https://github.com/National-COVID-Cohort-Collaborative/variants/blob/0143ddc7c0cb3357611ddec737e8f98b17f22b5e/EXAMPLE_N3C_20211215_METADATA.csv) for a sample .csv file. 


| Column name  | Description | Example |
| ------------- | ------------- | ------------- |
| Data_ID  | ID of the data at its origin; **for viral variant metadata submission, use the Accession ID returned by NCBI**  | U12345  |
| Synthetic_ID  | Hashed patient unique identifier; **for viral variant metadata submission, leave blank**  | N/A – leave blank for viral variant metadata submission  |
| Synthetic_ID_type  | Type of synthetic hashed ID used; **for viral variant metadata submission, leave blank**  | N/A – leave blank for viral variant metadata submission  |
| Data_type  | The type of data associated with the ID; **for viral variant metadata submission, use “Viral variant”**  | Viral variant  |
| Data_class  | The class of data associated with the data; **for viral variant metadata submission, use “Specimen”**  | Specimen  |


* Zip the crosswalk and metadata file together, using the following naming conventions:
    * Zip file:
        * Naming convention for file: VIRALVARIANT_ProjectID_SiteAbbreviation_Date.zip
        * ProjectID: N3C
        * Date format: YYYYMMDD
        * Example file name: VIRALVARIANT_N3C_UNC_20210401.zip
    * Crosswalk file:
        * Naming convention for file: SiteAbbreviation_ProjectID_Date_CROSSWALK.csv
        * ProjectID: N3C
        * Description: CROSSWALK
        * Date format: YYYYMMDD
        * Example file name: UNC_N3C_20210401_CROSSWALK.csv
    * Metadata file:
        * Naming convention for file: SiteAbbreviation_ProjectID_Date_METADATA.csv
        * ProjectID: N3C
        * Description: METADATA
        * Date format: YYYYMMDD
        * Example file name: UNC_N3C_20210401_METADATA.csv
* Send the .zip file to the Linkage Honest Broker following the steps in **Part 2 of the Datavant / Regenstrief Site Engagement Packet** to send the tokens to the Linkage Honest Broker. The Site Engagement Packet can be viewed at [datavant.com/n3c](https://datavant.com/n3c). If you don't have access and require it, contact [n3csupport@datavant.com](mailto:n3csupport@datavant.com). 




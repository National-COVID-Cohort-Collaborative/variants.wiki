Welcome to the N3C Viral Variants wiki! Follow the steps on this page to participate in viral variant linkage within N3C. 

### Overview
To augment EHR data within N3C for greater analytic context, your organization may submit viral variant summary data to the N3C Data Enclave, in addition to the regular EHR data you send today. There are three main phases to this process:
* **Phase 1: Viral variant summary data sent to N3C Data Enclave**: your organization or your sequencing lab will send viral variant summary data to the N3C Data Enclave as a separate, summary-only payload. 
* **Phase 2: Viral variant sequence data sent to NCBI Repository**: your sequencing lab will send viral variant sequence data to the NCBI Repository, along with your site’s local specimen ID. 
* **Phase 3: Tokens and crosswalk between Local Specimen ID, NCBI Accession ID, and N3C Patient ID sent to Linkage Honest Broker**: NCBI will send a crosswalk between your site’s submitted local specimen ID and the NCBI-generated Accession ID back to you. Use this crosswalk and your own crosswalk between the local specimen ID and your site's N3C Patient ID (the patient or person identifier sent to the N3C Data Enclave in your regular EHR payloads) to generate a third crosswalk between the Local Specimen ID, NCBI Accession ID, and the N3C Patient ID. Send this crosswalk to the Linkage Honest Broker with the required metadata. Additionally, use Datavant to generate de-identified tokens for the viral variant cohort and send them to the Linkage Honest Broker. 

You may implement all phases at once, or implement each phase individually over time. 


### Phase 1: Send viral variant summary to the N3C Data Enclave

* **Step 1: Create a crosswalk between your local specimen IDs and your site's N3C Patient IDs.** The N3C Patient ID is the person or patient identifier  you send in your regular N3C EHR payloads. For example:

    | Local_Specimen_ID  | Site_N3C_Patient_ID | 
    | ------------- | ------------- |
    | 503928499  | 89813356  | 
    | 528539481  | 89813356  |
    | 148537273  | 63058382  | 


    If the local specimen ID is considered PHI at your organization, you may obfuscate it in a repeatable manner and send that instead. In this instance, create and maintain a crosswalk between the original local specimen ID and the obfuscated specimen ID. For example: 

    | Local_Specimen_ID_Original  | Local_Specimen_ID_Obfuscated | 
    | ------------- | ------------- |
    | 503928499  | 63948485  | 
    | 528539481  | 23593954  |
    | 148537273  | 92385742  |

* **Step 2: Send viral variant summary data (zipped) to the N3C Data Enclave.**
    * Place the zip file in the same SFTP directory that you send your regular N3C EHR payload. 
    * Send the summary data as its own separate transaction, separate from your regular N3C EHR payload. 
    * Name the file accordingly: **{SiteName}\_ViralVariant\_{Date}.zip**  ``**IMPORTANT**``
    * You must include at least the following 4 fields. If you send additional fields, please provide a data dictionary (e.g., column definitions) so the N3C Data Enclave team knows how to map the data correctly. 

    | Column name  | Description | Example |
    | ------------- | ------------- | ------------- |
    | Local_Specimen_ID  | The local ID for the specimen at your organization. If the original local specimen ID is considered PHI, you may send an obfuscated ID. See Step 1 above.  | 503928499  |
    | Site_N3C_Patient_ID  | This is the same person or patient identifier you use for your EHR payloads to N3C  | 89813356  |
    | Specimen_Collection_Date  | The date the specimen was collected (MM/DD/YYYY). Apply the same treatment (i.e., date shifting) to this date as you do to other dates in the N3C EHR payload  | 11/04/2021  |
    | Viral_Variant_Summary  | A free text summary for the variant that should include at minimum the WHO variant name (i.e., Greek letter name, for example "Omicron") **OR** the Pango lineage (e.g., "B.1.1.529")  | B.1.617.2\|21J (Delta)\|USA: Connecticut\|CDCBI-CRSP_2Y5TF7OE6OJLBO74 |


### Phase 2. Submit sequence data to NCBI

* **Step 1. Submit sequence data to NCBI.** Your sequencing lab should [send the sequence data to the NCBI Repository](https://submit.ncbi.nlm.nih.gov/), along with the local specimen ID. This should be the same local specimen ID submitted to N3C in the viral variant summary in Phase 1. 
* **Step 2. Preserve Local Specimen ID and NCBI Accession ID crosswalk received from NCBI.** NCBI will generate an Accession ID for submitted sequences and send back a crosswalk between the Local Specimen ID and the NCBI Accession ID. **Preserve this crosswalk.** It will be used in Phase 3. The party that receives this crosswalk (e.g., the health system or the sequencing lab) depends on your account settings with NCBI. 


### Phase 3. Submit tokens and crosswalks to the Linkage Honest Broker (LHB)

* **Step 1. Generate tokens for tested patients and send to the LHB**
    * If your organization is sending viral variant data only for participants in your N3C COVID cohort, you should have already generated tokens and sent them to the LHB as part of your regular N3C PPRL participation and you can skip this step. 
    * If you haven't sent tokens yet, follow the steps in **Parts 1 and 2 of the Datavant / Regenstrief Site Engagement Packet** to generate Datavant tokens and send them to the Linkage Honest Broker. Assign an N3C Patient ID to these patients as normal. The Site Engagement Packet can be viewed at [datavant.com/n3c](https://datavant.com/n3c). If you don't have access and require it, contact [n3csupport@datavant.com](mailto:n3csupport@datavant.com). 

* **Step 2. Create crosswalk and metadata file to send to the Linkage Honest Broker.** 
    * Use the crosswalk between the Local Specimen ID and the Accession ID that NCBI sent back and you preserved (Phase 2, Step 2), along with the crosswalk between the Local Specimen ID and N3C Patient ID (Phase 1, Step 1), to create a crosswalk between the Local Specimen ID, the Accession ID, and the N3C Patient ID. Refer to the [Crosswalk example](https://github.com/National-COVID-Cohort-Collaborative/variants/blob/0143ddc7c0cb3357611ddec737e8f98b17f22b5e/EXAMPLE_N3C_20211215_CROSSWALK.csv) for a sample .csv file.
    * **Note**: If you sent an obfuscated Local Specimen ID to the N3C Data Enclave in Phase 1, you should send that same obfuscated Local Specimen ID to the Linkage Honest Broker. In that scenario, use the crosswalk between the original Local Specimen ID and the obfuscated Local Specimen ID (see Phase 1, Step 1) to associate the obfuscated Local Specimen ID with the NCBI Accession ID and N3C Patient ID. 
    * Create a metadata file, saved as a .csv file, for the crosswalk according to the below specifications. Refer to the [Metadata example](https://github.com/National-COVID-Cohort-Collaborative/variants/blob/0143ddc7c0cb3357611ddec737e8f98b17f22b5e/EXAMPLE_N3C_20211215_METADATA.csv) for a sample .csv file. 

    Crosswalk example: 

    | Local Specimen ID  | Accession ID | N3C Patient ID |
    | ------------- | ------------- | ------------- |
    | 503928499  | U12345  | 89813356  |

    Metadata example:

    | Column name  | Description | Example |
    | ------------- | ------------- | ------------- |
    | Data_ID  | ID of the data at its origin; **for viral variant metadata submission, use the Accession ID returned by NCBI**  | U12345  |
    | Data_ID_type  | ID type of the data at its origin; **for viral variant metadata submission, use "Accession ID"**  | Accession ID  |
    | Synthetic_ID  | Hashed patient unique identifier; **for viral variant metadata submission, leave blank**  | N/A – leave blank for viral variant metadata submission  |
    | Synthetic_ID_type  | Type of synthetic hashed ID used; **for viral variant metadata submission, leave blank**  | N/A – leave blank for viral variant metadata submission  |
    | Data_type  | The type of data associated with the ID; **for viral variant metadata submission, use “Viral variant”**  | Viral variant  |
    | Data_class  | The class of data associated with the data; **for viral variant metadata submission, use “Specimen”**  | Specimen  |

* **Step 3. Send crosswalk and metadata files to the Linkage Honest Broker.** 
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
    * Send the .zip file to the Linkage Honest Broker following the steps in **Part 2 of the Datavant / Regenstrief Site Engagement Packet**. The Site Engagement Packet can be viewed at [datavant.com/n3c](https://datavant.com/n3c). If you don't have access and require it, contact [n3csupport@datavant.com](mailto:n3csupport@datavant.com). 

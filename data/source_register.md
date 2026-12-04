# Data Source Register and Dictionary

## 1. Source Strategy
To satisfy the dual requirements of historical analysis and the live interactive discovery module, we will utilize two distinct data pipelines:

*   **Primary Historical Source (Analytics):** A static snapshot or bulk extract from a permitted Jobs API (e.g., Techmap free sample, jobdataapi trial, or an open Kaggle dataset strictly filtered for Kenya).
*   **Live Discovery Source (Interactive Module):** A public API endpoint or permitted RSS feed to fetch active roles on demand. 
*   **Macro Context:** Kenya Labour Market Information System (KLMIS) for high-level statistics in our final report.

## 2. Target Data Schema
Every row in our raw dataset will ideally map to this structure:
*   `job_id`: Unique identifier from the source.
*   `job_title`: The advertised position.
*   `company`: Employer name.
*   `location`: City/County (e.g., Nairobi, Mombasa).
*   `work_mode`: Remote, Hybrid, On-site.
*   `job_type`: Full-time, Internship, Contract.
*   `description`: The full text of the advertisement (used for skill extraction).
*   `date_posted`: Date the job was listed.
*   `source`: Origin of the data.
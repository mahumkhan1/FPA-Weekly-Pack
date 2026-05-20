# FP&A Weekly Business Review Pack

1. What This Is:  
   The FP&A team at Vantage Group spends four to six hours every Monday pulling
   revenue actuals, pipeline data, and membership numbers from three separate
   systems, reconciling them against plan, and writing a one-page narrative for
   the CFO. This tool compresses that process to under five minutes.
   The approach is a Claude Project configured with an engineered system prompt.  

   The analyst uploads two files, types a one-line trigger, and receives the
   complete formatted narrative. This way there is no code, no terminal, no technical setup. This approach was chosen deliberately over a Python script because the person running this every Monday is not technical and cannot execute code. A Claude Project gives her a URL she can bookmark, a file upload interface she already knows how to use, and output she can copy directly into an email. The core artifact is the system prompt: it encodes the variance logic, the CFO's two non-negotiable formatting requirements, the data quality detection rules, and the narrative structure. Iterating on the prompt is how this tool improves over time.

2. How It Works:  
   Data flow: analyst uploads Vantage_Group_Weekly_BVR_Data.xlsx and Vantage_Group_Pipeline_Export.csv → types "Run week ending [date]" → Claude reads both files, computes all metrics, checks for anomalies, and writes the narrative. The two files are treated as separate source systems and are never assumed to be pre-joined.
   
   What the prompt computes from raw inputs (never trusted from pre-filled columns):
   - Net MRR = New MRR − Churned MRR
   - Total Revenue = Net MRR + Services Revenue
   - All plan vs. actual variances in dollar and percent terms
   - Services Revenue plan (implied as Total Rev Plan − Net MRR Plan, since the
     xlsx does not include a standalone services plan column)
   - Net new members = New Members − Churned Members
   
   What the prompt reads directly from the files:
   - Weekly actuals (Sheet 1) and plan figures (Sheet 2) from the xlsx
   - Pipeline stage, ACV, close dates, and rep notes from the CSV
   
   What the prompt cannot compute and will not guess:
   - ARR run-rate (requires total MRR base; the xlsx shows only weekly net
     changes, not the cumulative base)
   - Full-year revenue forecast (requires annual plan file not provided)

3. Data Quality Issues Found
   - The Mar 7 Services_Revenue gap, OPP-1005 typo, OPP-1010 missing date, future-dated records
        - For gaps or typos in the data, there are data gaps and data quality rules to ensure there are no hallucinations of values.
        - Those data values are then flagged in the report for the analyst to review before they send it over to relevant parties.
   - The Apr 25 churn spike is surfaced as a carryover item in the HEADLINE and detailed in RISKS
        - Made the assumption that even though it wasn't in the past week, it is a still a relevant piece of information for CFO to review.
   

4. Assumptions Made
   - For Mar 7 gap: Services_Revenue plan implied from Total_Rev_Plan − Net_MRR_Plan
   - Pipeline last_updated interpreted as CRM export timestamp as some dates were after May 2nd
   - ARR not computable from this export as it requires total MRR base and data only has weekly changes
   

5. To Productionize With Live Data
   - Replace xlsx upload with billing platform API
   - Replace csv upload with Salesforce/HubSpot export hook
   - Schedule Monday 7am run via automation (Zapier, Make, or Python cron)
   - Can also save tokens by using Python scripts to parse the data

6. Known Limitations
   - Claude can miscalculate; all numbers should be spot-checked before sending
   - no memory between weeks — context resets each Monday
   - narrative quality depends on rep notes quality in the CRM
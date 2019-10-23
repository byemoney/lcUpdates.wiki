# Welcome to The Learning Center Project

The Learning Center project has undergone many iterations and utilizes data from BigQuery.  The main data files used are as follows.
*  nu-skin-corp.ONBOARDING.SUMMARY
*  nu-skin-corp.REPORTING.SUMMARY_MONTH_ONBOARDING_3KnnMatch
*  nu-skin-corp.ONBOARDING.BADGES_ACHIEVED
*  nu-skin-corp.ONBOARDING.BADGES
*  nu-skin-corp.EDW.ORDER_LIN_ITM_KITS
*  nu-skin-corp.EDW.DIST_CUST
*  nu-skin-corp.KPIR_FLAG_DTL
*  nu-skin-corp.ONBOARDING.SUMMARY_NEW_6MO_LTDAT

The general steps are listed below
1. Python code that pulls Rallyware data from SFTP server is triggered with a google apps script each morning.  The new Rallyware data is dumped into BigQuery 
     Trigger: (https://script.google.com/d/1-L8J9RNWqpk0kYxsh84DbXz-GA6c5EauDSJqXE5FXjY3q9NJdNBihr54/edit?usp=sharing)
     Documentation from Brian Del Rosario (https://confluence.nuskin.com/x/BpnmAg) 
2. Pull data from BigQuery with a sql query that joins  




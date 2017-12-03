Welcome to the com.castsoftware.uc.apache.wicket wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support, especially end to end transaction identification, for **Apache Wicket** framework. 

# In what situation should you install this extension?
When your Java application uses Apache Wicket presentation framework.

# Apache Wicket versions compatibility

This extension is compatible with all recent versions of Apache Wicket.

Versions encountered in the field:
* Apache Wicket 1.4.18
* Apache Wicket 1.5.7
* Apache Wicket 6.0.1

# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.6, and will be also in future versions.
It relies on Extension SDK.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.
If installed after a first JEE snapshot, the specific quality rules must be imported from Dashboard Service prior the first snapshot with JBoss Drools rules:
* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique Import Assessment Model is sufficient.

# Operation instructions

## Source preparation and analysis configuration instructions

Run a normal JEE analysis.   

## Analysis processing

TODO : See PSFT security extension (Application level log)     

## Checks to be performed upon analysis


# What results can you expect?

New quality rules will be visible in CAST Dashboards.
They are contributing to X different Technical Criteria as follow:

## List of quality rules - per technical criteria

| 61004       | Architecture - OS and Platform Independence         | 
| ------------|:----------------------------------------------------|
| 2979000     | Wicket: blabla                                      |



# Known issues

- TOBE completed     


# Limitations and potential enhancements

- TOBE completed
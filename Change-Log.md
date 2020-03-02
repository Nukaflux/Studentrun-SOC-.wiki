# 2/26/20  

### Raspberry Pi Progress:  

* Flashed Raspbian Distro on both Pis  

* Installed OVPN on both Pis 

* 4k native support confirmed working, through direct hdmi plugin behind the TV.  

* Changed wallpapers to SOC wallpaper  

* Renamed each pi’s hostname to each siem  

**TODO:** install SDC VPN .ovpn files on all three pis 

Current problems, Sometimes the undervolts and crashes, will look into it 

**Splunk Progress: ** 

* Installed and integrated TruSTAR LACL threat feed!  

****In progress:**** phantom playbooks and automation  

# # SPLUNK TruSTAR integration without Splunk Enterprise Security edition SETUP:  

This section explains the required Dependencies to install TruSTAR onto our Splunk Instance here at the SDC.  

**Required dependencies:  **

 ** TruSTAR App for Splunk (App): **This is the user interface component for the TruSTAR integration. It is composed an overview dashboard and tables that display IOCs and reports from Station. The App monitors the indexes you specify for the presence of IOCs that the TruSTAR TA has copied from Station into the Splunk index you've chosen. 

**Technology Add-on for TruSTAR (TA): **The back-end component fetches reports and IOC data from selected enclaves in TruSTAR Station and indexes them for use with the Splunk search tool. 

Creating a single index that the TruSTAR TA can forward data to.  

Configuring the TruSTAR TA to refer the created index.  In this case our current named index is set to forward to trustar_app_ta_logs. To edit this, login to the Splunk web app and navigate to Settings/DATA/Indexs 

An API key, API Secret Key, and LACL Enclave ID from your TruStar Account.  

 

**OUR Procedure:**  

1. Created the Index trustar_app_ta  

1. Navigated to Settings/DATA/Indexs  

1. Created index titled: trustar_app_ta  

1. Click save  

 

 

 

 

**Installation of Both TruSTAR App for Splunk (App) and technology Add-on for TruSTAR (TA):  **

* Downloaded the files App files for both TruStar Apps. The app on splunk base is not up to date (version 1.0.9 as of 2/25/19).  

**TruStar Technology Add-On:** Download Link  

**TruStar App for Splunk:** Download Link 

* Login using Admin Credentials on Splunk Web App  

* Install the TruSTAR files using the Splunk web app user interface 

* Select Apps -> Manage Apps from the main menu bar. 

* Click on install app from file 

* Splunk Enterprise will Restart for each app  

* Splunk_Install_Figure5 

**Configuration of TA app!  **

Login to the Splunk node with  admin account. Admin Credentials in Keepass Database for the SOC.   

Went to Settings -> Data -> Data Inputs to display the Inputs page 

Selected TruSTAR Configuration in the Local Inputs section. 

 

 

Filled in the configuration details (see TA Configuration Parameters below). 

Entered Api Key and Api Secret key from TruStar Account (profile/API on company website)  

Entered LACL enclave id  

Enabled data collection 

Click>save  

TA Configuration Parameters 

Parameter 

Required 

Description 

Rest Input Name 

Yes 

The name of rest modular input. Each Modular Input name must be unique and use alphanumeric characters only; you cannot use special characters.  

Name it "trustar001" - If you need to delete this REST input and create a new one in future, you will need to use a new name (Ex:  "trustar002").  

URL to Connect 

Yes 

The TruSTAR station URL from which data is collected by executing API calls. Set this parameter to https://station.trustar.co 

API Authentication Key 

Yes 

Used to make API calls. You can find this Key in the TruSTAR Station web interface under Settings-> API. How to find your API Key 

The Key is in clear text at the time of new modular input creation. On save of Modular input, the Key is encrypted and stored at the /storage/password entity of Splunk.  

API Secret 

Yes 

Used when making API calls. Available under Settings-> API on TruSTAR Station. How to find your API Secret 

The Secret in clear text at the time of new modular input creation. On save of Modular input, Secret key is encrypted and stored at the /storage/password entity of Splunk. 

Date (UTC in "YYYY-MM-DD hh:mm:ss" format) 

Optional 

Submission date/timestamp for the oldest report you want to import into Splunk.  

The default (blank) will import data from all enclaves you specify for the past 90 days.   

SSL Certificate Path 

Optional 

Path of SSL Certificate that will be used while executing any API request to TruSTAR station. Leave this parameter blank if you are using a CA signed certificate. 

Enable Data Collection 

Yes  

Signals TA to begin importing data from the TruSTAR enclaves specified in the Enclave IDs field as soon as the configuration changes are saved. 

Enclave IDs 

Yes 

The enclave(s) to import data from. Specify the Enclave ID (alphanumeric id next to enclave name in TruSTAR Station). To import data from multiple enclaves, separate each enclave ID with a comma and no spaces: 

 

In this case Input LACL Enclave ID! 

 

Retrieving your Enclave IDs 

Best Practices 

Avoid importing from more enclaves than you need to as each one takes time to process. 

To import data from enclaves whose data quality/reliability is unknown, consider setting up the TruSTAR TA on an a different Splunk Heavy Forwarder and use secondary TA to import data from those enclaves into the same index as your primary heavy forwarder/TA, but using a different set of API credentials than your primary TA.  TruSTAR limits the number of API calls a set of API credentials can make each minute. 

If you need to reach further back in time for certain enclaves, set up additional TAs on other heavy forwarders and configure each TA to import from a unique set of enclaves and time windows. Make sure that all of the TAs import the data into the same index so the TruSTAR App can view and search all the data. 

HTTPS Proxy Address 

Optional 

Proxy address to use for communication with the TruSTAR station, e.g. http://10.10.1.10 

Note: If you are using a ZScaler proxy and have issues communicating with Station, contact TruSTAR support. 

HTTPS Proxy Port 

Optional 

Proxy port to use for communication with the TruSTAR station e.g. 3128 

HTTPS Proxy Username 

Optional 

Proxy username. Check with your system administrator or helpdesk for this information. 

HTTPS Proxy Password 

Optional 

Proxy password. Check with your system administrator or helpdesk for this information. 

Enclave types for fetching Priority Score 

Optional 

Type of enclaves being accessed. Values are INTERNAL (default), OPEN, CLOSED, or blank.   

If you specify multiple types, use commas to separate the values (no spaces are allowed).Note: On-premises installations should leave this field blank. If you cannot save the configuration settings with this field left blank, set the value to OPEN and restrict the Station user account access to only those open-source enclaves that you want to import into Splunk.   

Best Practices 

Don't have the TA fetch any priority scores, as this will drastically increase the amount of time it takes to get indicators into your index.  

Do not have the TA not import any data from Open Sources enclaves into your Splunk index. You can see the types of enclaves being accessed in the Web user interface where you view reports.  

Ensure that the Station user account whose API credentials you are using in the Splunk rest input has read-only permission in Station to the enclaves you want to import to your Splunk index. 

Interval 

Optional 

Polling interval in seconds. This is the amount of time (in seconds) that the TA will wait before polling the TruSTAR enclaves whose IDs you entered in the "Enclave IDs" box for new indicators or reports to import into Splunk. 

Best Practices 

Set the value to 86400 (once/day) initially. After it has completed the initial download, you can lower the interval to 3600 (once/hr).  

Avoid importing data from TruSTAR far back in time. The further back in time you go, the longer the import process takes before the indicators actually post to your index). 

Set sourcetype 

Optional 

Standard Splunk field. Options are AUTOMATIC (default) or MANUAL. 

Index 

Optional 

The index to be used for TruSTAR data. You should see the trustar index in the drop-down menu. If you do not, the Heavy Forwarder may not be correctly configured (see the FAQ - Splunk Integration file), or it may not be communicating properly with your indexers/indexer cluster.   

You must also change the macro definition. See the Changing Macro Definition instructions below. 

 

 
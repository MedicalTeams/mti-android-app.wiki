# Welcome to the mti-android-app wiki!
## **Project Overview**
_TODO: inset overview here_
## **Application Workflow Overview**
### Device Tracking: 
Once installed, the device that is using the application must be registered in the database and set as an active device.  This is set in the database but managed by the webservice.

### **Application**
* All online interaction with the app occurs via the web service.
* The app should indicate the number of records that have not been synched that are currently on the device.
* The app should indicate to the user if they are not using the most recent version.
* The app will check for new updates for constant lists (dropdowns) once daily.
* Information is written to a file on the device named: '' Tally File '' and can be found on the device by navigating to: Computer\[device name]\Tablet\Android\data\org.mti.hip\files\tally_file Example: Computer\MTI UG4 (SM-T330NU)\Tablet\Android\data\org.mti.hip\files\tally_file (Open with Notepad – which will contain json strings)
* The app will manage the Tally file content.  All records that are un-synched should be left on this file. Records that have been synched over 24 hours previously can be deleted and should be marked as sent = True.
* The app will post records to the webservice on 2 events: 
(1) The user submits a new record (visit).  At this time the app will attempt to send ALL un-synched records. 
(2) The user manually clicks on the "Synch Button" which is only available when there are un-synched records and a network connection.
* When records have been entered on the device and not posted, if a connection is available a "Synch" button will appear offering the user the ability to transmit the records. Notifications will be colorized if "unsynched" records exist.  Orange if any are from the current day, Red if they are from a prior day.
# Flow Charts

The following below are flowcharts that briefly explains the process of each functionality in the App-To-Date application

## Latest Version Flow Chart
The flowchart below shows the process of how the latest version is determined. Using selenium, data is being collected about the latest version of (Python, Selenium and Chrome). They are all stored in a unique variable.
The Second process is collecting the versions of the stack from the users device. These are as well stored in a unique variable. Finally, these variables are compared and acted accordingly towards their result

![](https://github.com/Tamer7/VersionCheck/blob/master/Images/Flowchart/versionFlowchart.png)


## Subscribe Flow Chart
The flowchart below shows the process of the subscribe button. Once the input field is filled with an email and the button is pressed, the code function checks if any email of the inputted sort exists, if it does it shows an error. If not the email is added to the SQLite3 Database, and the mail function is provoked to send mails to the email.

![](https://github.com/Tamer7/VersionCheck/blob/master/Images/Flowchart/subscribeFlow.png)


## Unsubscribe Flow Chart
The flowchart below shows the process of the unsubscribe button. Once the input field is filled with the desired email to be removed and the button is pressed, the code function checks if any email of the inputted data exists, if it doesn't exist it shows an error. If the email is present in the database, it removes it and emails will no longer be sent to this specified email address. 

![](https://github.com/Tamer7/VersionCheck/blob/master/Images/Flowchart/unsubscribeFlow.png)



# Epic User case
The epic case below shows the features the user can do with the application, the user can subscribe for recent updates, unsubscribe for updates and also leave feedback to our website.

![](https://github.com/Tamer7/VersionCheck/blob/master/Images/Flowchart/epiccase.png)



# Installation
 1. Download and install Python 3 or higher from <a href="https://www.python.org/downloads/">here</a>
 2. Clone this repo to your local machine using:
  ```bash
 git clone https://github.com/Tamer7/VersionCheck.git
 ```
 3. Navigate and open the "VersionApp" Folder in your Editor:
```bash
Folder "VersionApp"
Note: Ignore the Screenshot and Website Folder
```
 
 4. Download the required packages by typing:
 ```bash
pip install -r requirements.txt
```
 5. Download Chrome Webdriver from <a href="https://chromedriver.chromium.org/downloads">here</a>
 6. Navigate to this section of the code and replace to your Chrome Webdriver Path
``` python
self.driver = webdriver.Chrome("INSERT DRIVER PATH HERE", options=self.options)
```
 7. To recieve emails using this application, locate the "email" function, and locate the following code and change them accordinly to your sending email and password
``` python
username = Safe.username
password = Safe.password

 # CHANGE TO (Your desired sending email address, gmail preferably)
 
 username = test123@gmail.com
 password = Test12345
```

# Demo

* Once the application is loaded, input your email address and you should be set to start receiving updates whenever you run the application

  ![](https://github.com/Tamer7/VersionCheck/blob/master/Images/emailsubscribe.png)


* Check your email, and you should receive something similar to the picture below 

  ![](https://github.com/Tamer7/VersionCheck/blob/master/Images/emailnot.png)

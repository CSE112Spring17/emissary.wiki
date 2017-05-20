![Emissary](https://40.media.tumblr.com/85fc2f3596db975796d77740cecaef6f/tumblr_o440us5LHF1rqkbduo1_250.png)
---

[Emissary](http://webstormtroopers.herokuapp.com) is a web application designed to streamline the check-in process for small businesses.  
**This web application was developed and tested using Google Chrome.**

---

Technologies
---
####**Node.js**  
Used as a cross-platform runtime environment for the web application.  It is a JavaScript based framework that is used to develop I/O web applications. It allows you to preview a local copy of the web application as you make changes.

####**MongoDB**  
Used as a cross-platform document-oriented database for the web application. This allows user information in the database to be added, removed or modified. The JSON files contain data will be saved so that information can be retrieved for later reuse.

####**jQuery**  
Used as a cross-platform JavaScript library to simplify client-side scripting of HTML. The library is used to write functions of how the web application should behave. jQuery was also used to capture events when users click certain navigation tabs to move to another link. More importantly, jQuery helps with developing a responsive web application using AJAX technology.

####**New Relic**  
Software as a service model used to monitor web applications in real-time. By recording deploys, you can save time when you look for reason for performance improvements. Tracking is also an important feature, you can add traces to any function in your code to track critical parts of the code.
>![New Relic Screenshot](https://40.media.tumblr.com/62097e854ad36f2e8f890ae3e3135d79/tumblr_o47f5yO97F1u5w5b9o2_r1_500.png)

####**Socket.io**  
JavaScript library used for real-time applications and provides communication between web clients and servers. The main functionality in our app is that it allows previews of real time check-ins from the users.

####**Selenium/Selenium Builder/Sauce Labs**  
Selenium is a testing framework that allows test scripts to be made through recording actions.  These scripts are made by using [Selenium Builder](http://seleniumbuilder.github.io/se-builder/) on Firefox in conjunction with [Sauce Labs](https://saucelabs.com).  Please refer to [[Deployment|07) Deployment]] for details regarding using Selenium.

####**Istanbul**  
Istanbul is a Javascript code coverage tool to track statement, branch, and function coverage.
>![Istanbul Screenshot](https://36.media.tumblr.com/808591568b6ab7adae079f4f94af9976/tumblr_o47f5yO97F1u5w5b9o3_r1_500.png)

####**NPM**  
Node package manager used as the default package manager for the JavaScript runtime environment, Node.js. The npm runs through the command lines and manages the dependencies for our application. 

####**Google Analytics**  
Google Analytics allows the owner of Emissary to see analytics like page views, conversion rates, and the like.  For this to work, the owner must login with the account linked as the application administrator while using Google Chrome.

**Note**:  Google Analytics can only work with the specific Gmail account linked to the analytics run on the site.

####**[[Slack Integration|12) Slack Integration]]**  
Optional Slack integration found in settings.  Please refer to the Slack Integration page for more details.

**Note**: Be sure to use your own access keys to link to your own accounts for services like New Relic, Istanbul, etc...

---

######Emissary © WebStormTroopers 2016
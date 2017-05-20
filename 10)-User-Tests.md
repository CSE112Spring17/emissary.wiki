**Regarding Selenium**:  
>1. To use Selenium and build test scripts, please install [Selenium Builder](http://seleniumbuilder.github.io/se-builder/) for Firefox and set up an account with [Sauce Labs](https://saucelabs.com/).  
2. While on the page you want to test, right click and select "Launch Selenium Builder" (should be under "Inspect Element").  The builder should launch.  
3. Click >>Manage plugins and install the **Sauce for Selenium Builder**.  Return to the original view.  
4. Click the "Record" button to start recording.  Here, you can select "File>Sauce Settings" from the menu bar at the top.  
5. Enter in your Sauce Lab username and the Access Key.  Find your Access Key on your "My Profile" page in Sauce Labs.  
6. Click around to generate your test.  When you are done, click "Stop recording".  
7. To run the test, select "Run>Run on Selenium Server".  This will bring up Selenium Server Settings.  Add in your Host:Port of Selenium Server from Sauce Labs.  You will find it under Automated Tests when you have no tests.  
8. Hit "Run" to start the test.  You can watch a video of your test being emulated on Sauce Labs under the Automated Tests.  
9. "File>Export" the script to save it as a `.json` file.  This file can be used to repeat the tests through "File>Open a script or suite".  Move this file into the `client\test\selenium` folder.

>**Example of Successful Selenium Script Run on Builder**  
![SUCCESS](https://40.media.tumblr.com/1a557fce3412955d642f5dfaf65fc464/tumblr_o47f5yO97F1u5w5b9o1_500.png)

**Note**: At some point, it is possible that, when trying to run the script on the Selenium Server, you will be asked to authenticate.  I don't know what user name and password it wants, but I managed to get rid of it by uninstalling and reinstalling the Sauce Lab plugin.

---

**Landing Page Test**  
* should reach the landing(index) page: <http://webstormtroopers.herokuapp.com>  
* should detect logo  
* should detect "HOME"  
* should detect "FEATURES"  
* should detect "PRICING"  
* should detect "LOGIN"  
* should detect "SIGN-UP"  
* should detect "CUSTOMIZABLE"  
* should detect "SLACK"  
* should detect "24/7 SUPPORT"  
* should detect "Free Trial"  
* should detect "Subscription"  
* should detect "Sign up for a free trial of Emissary now!"  
* should detect the footer  
* should detect "HOME"  
* should detect "Checking In Made Simple"  
* should detect "Copyright © Emissary - All Rights Reserved."  

**Sign Up Page Test**  
* should reach the sign up page: <http://webstormtroopers.herokuapp.com/signup.html>  
* should detect "Step 1/2:"  
* should detect "Create a company"  
* should detect Company Name field  
* should detect Company Email field  
* should detect Company Phone field  
* should detect "Next"  
* should set the Company Name  
* should set the Company Email  
* should set the Company Phone  
* should click "Next" button  
* should detect "Step 2/2:"  
* should detect "Create an user account"  
* should detect First Name field  
* should detect Last Name field  
* should detect Email field  
* should detect Phone Number field  
* should detect Password field  
* should detect Confirm Password field  
* should detect "Next"  
* should set First Name  
* should set Last Name   
* should set Email  
* should set Phone Number  
* should set Password  
* should set Confirm Password  

**Note**: There are values set, but they can be changed in the `signup.json` test file.

**Login Page Test**  
* should reach the login page: <http://webstormtroopers.herokuapp.com/login.html>  
* should detect Emissary logo  
* should detect "Dear user, log in to access the admin area"  
* should detect small person glyph in Email field  
* should detect Email field  
* should detect Password field  
* should detect "Login"  
* should detect "Forgot Password"  
* should detect "ToS"  
* should detect "Privacy Policy"  

**Forgot Password Page Test**  
* should reach the forgot password page: <http://webstormtroopers.herokuapp.com/forgot-password.html>  
* should detect Emissary logo  
* should detect "Enter your email, and we will send the reset link"  
* should detect Email field  
* should detect "Send Reset Link"  
* should detect "Return to Login Page"  
* should detect "ToS"  
* should detect "Privacy Policy"  
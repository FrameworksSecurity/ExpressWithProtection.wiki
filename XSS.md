_In this section, you're going to learn how to hack the posts application (MVCBlogs) by using malicious javascript code._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/k1RWmDc"><img src="https://i.ibb.co/FVSjHY7/express1.png" alt="express1" border="0"></a>

4. You'll see a simple form, write whatever you want on Title Field, and copy the following code on Description Field:

`<script>alert('Hi, Lack of Security');</script>`

_This script will execute a Pop-Up with the message "**Hi, Lack of Security.**"_

<a href="https://ibb.co/YfTB7jF"><img src="https://i.ibb.co/c2XhcTS/xss1.jpg" alt="xss1" border="0"></a>

5. Save by clicking on _"**Submit**"._

_You'll see this pop-up:_

<a href="https://ibb.co/svBPLKf"><img src="https://i.ibb.co/jvp57yN/xss2.jpg" alt="xss2" border="0"></a>

6. Click on "Ok."

<a href="https://ibb.co/QPXBc8M"><img src="https://i.ibb.co/dP79cbD/xss3.jpg" alt="xss3" border="0"></a>

_You'll see that script was executed which it's a considerable risk for this Web Application if manages sensitive data like Passwords, Credit Numbers, etc._

_This type of attack is a "_**Stored XSS**_" because the script is kept in the server, which means every time you refresh or enter "**http://127.0.0.1:8000/posts**" the script will always be executed._

## Checking Database

_You can confirm that the information saved through the previous form is in the Database._

_1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity just log in again by writing in username **_root_** and clicking on "Go")._

_1a. Expand "**blog.**"_

_1b. Expand "**blog_express.**"_

_1c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/F8VbXG9/express2.png" alt="express2" border="0"></a>

_You can check that script was saved, which means the "**Stored XSS**" attack was successful. **So you need to delete that data in the Database.**_

_2. Finally, click on **Delete.**_

<a href="https://ibb.co/hX9khx1"><img src="https://i.ibb.co/dbMS1sJ/xss5.jpg" alt="xss5" border="0"></a>

Note: If you want to protect against this vulnerability, you must follow this wiki: [Protection xss](https://github.com/FrameworksSecurity/ExpressWithProtection/wiki/XSS)


## XSS Vulnerability

ExpressJS is using EJS as template engines through tags, the one we are using is "**<%-**" (Line 9 and 12) which doesn't escape the value given to the HTML form, therefore, this web application cannot be protected against XSS attacks.

<a href="https://ibb.co/CWSQbGX"><img src="https://i.ibb.co/rvXHxrL/express3.png" alt="express3" border="0"></a>
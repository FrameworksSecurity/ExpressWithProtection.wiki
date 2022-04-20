_In this section, you're going to learn how to hack the posts application (MVCBlogs) by using malicious javascript code._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/k1RWmDc"><img src="https://i.ibb.co/FVSjHY7/express1.png" alt="express1" border="0"></a>

4. You'll see a simple form, write whatever you want on Title Field, and copy the following code on Description Field:

`<script>alert('Hi, Lack of Security');</script>`

_This script should execute a Pop-Up with the message "**Hi, Lack of Security**", which it's not going to happen because the application is protected._

<a href="https://ibb.co/YfTB7jF"><img src="https://i.ibb.co/c2XhcTS/xss1.jpg" alt="xss1" border="0"></a>

5. Save by clicking on _"**Submit**"._

<a href="https://ibb.co/SK82hB8"><img src="https://i.ibb.co/0fSkgrS/xssprote1.png" alt="xssprote1" border="0"></a>

_As you can see, The Web Application saved the data successfully. The previous code `<script>alert('Hi, Lack of Security');</script>` should have executed a Pop-Up but It was saved as plain text instead._

## Checking Database

_You can confirm that the information saved through the previous form is in the Database._

_1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity just log in again by writing in username **_root_** and clicking on "Go")._

_1a. Expand "**blog.**"_

_1b. Expand "**blog_express.**"_

_1c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/F8VbXG9/express2.png" alt="express2" border="0"></a>

<a href="https://ibb.co/hX9khx1"><img src="https://i.ibb.co/dbMS1sJ/xss5.jpg" alt="xss5" border="0"></a>

**This means that the text you entered was saved successfully as plain text and not as a script.**

## Applied Code to Protection

ExpressJS is using EJS as template engines through tags, the one we are using is "**<%=**" (Line 9 and 12) which escapes the value given to the HTML form, therefore, this web application can be protected against XSS attacks.

<a href="https://ibb.co/0cdLCS0"><img src="https://i.ibb.co/475L8Gb/xssprote2.png" alt="xssprote2" border="0"></a>
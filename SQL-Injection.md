_In this section, you will learn how to hack a Database through a post-type application by using a malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or the "**POSTS**" tab.

<a href="https://ibb.co/k1RWmDc"><img src="https://i.ibb.co/FVSjHY7/express1.png" alt="express1" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE posts RENAME hacked; (SELECT * FROM posts WHERE '1'='1`

<a href="https://ibb.co/jfZKwfJ"><img src="https://i.ibb.co/W5p9z5V/Express-1.jpg" alt="Express-1" border="0"></a>

5. Click on "Submit".

<a href="https://ibb.co/1nmdqVs"><img src="https://i.ibb.co/59Rn8DY/Express-1-protected.jpg" alt="Express-1-protected" border="0"></a>

As you can see, the data was saved successfully, even though you have entered a SQL query, the Web Application is protected against any query inserted in the Web Application' Database.

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_express.**"_

_1c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/kytDkjp/Express-2-protected.jpg" alt="Express-2-protected" border="0"></a>

<a href="https://ibb.co/S6zyS4w"><img src="https://i.ibb.co/Gdqpm4Q/Express-3-protected.jpg" alt="Express-3-protected" border="0"></a>

**_With this project, you avoided a SQL query being executed in the Database making issues like data erasing, data leaking, etc._**

## Applied Code to Protection

Express doesn't come with protection against SQL Injection, so we decided to use an ORM system to protect against SQL Injection automatically named _Sequelize_, line 41 - [blog-> Controllers-> PostController.py](https://github.com/FrameworksSecurity/ExpressWithProtection/blob/master/blog/Controllers/PostController.py). 

<a href="https://ibb.co/VSmsVfp"><img src="https://i.ibb.co/WytLnmp/Express-5-protectedpng.png" alt="Express-5-protectedpng" border="0"></a>
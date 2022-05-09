_In this section, you will learn how to forbid any external web pages, programs, or mobile apps to make an unauthorized POST petition to this web application (MVCBlogExpress)._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/k1RWmDc"><img src="https://i.ibb.co/FVSjHY7/express1.png" alt="express1" border="0"></a>

4. Write whatever you want (Both post title and post description fields are both required) and click on "Submit".

<a href="https://ibb.co/wSY1h0F"><img src="https://i.ibb.co/dP7y4Ww/ccc11.jpg" alt="ccc11" border="0"></a>

**_You just check that the application works normally._**

## Postman

_In the previous section, you added a post successfully but it's necessary to check that the last form will be the **only** option to add a post by forbidding to add information from other sources like web pages or mobile apps to do it. So you're going to add a post from an external app, in this case, you can use the **Postman** program._

1. Download and Install it: **https://www.postman.com/downloads/**.

2. Change HTTP Method (By Clicking) from "**GET**" to "**POST**".

<a href="https://ibb.co/QMPRh23"><img src="https://i.ibb.co/L1xWBLX/csrf1.png" alt="csrf1" border="0"></a>

3. Copy the following URL on the _"Request URL" field._ 

`http://127.0.0.1:8000/posts/save`

<a href="https://ibb.co/cbQvnJW"><img src="https://i.ibb.co/dbDcYBN/csrf2.png" alt="csrf2" border="0"></a>

4. Click on the "Body" tab, next click on "raw" and change **"Text"** to **"JSON"**.

<a href="https://ibb.co/4PzXjmV"><img src="https://i.ibb.co/zGpBSn4/express4.png" alt="express4" border="0"></a>

5. Add the following code to the blank space.

`{
    "title":"Article",
    "description":"The best article of the world"
}`

<a href="https://ibb.co/v4Pdyh4"><img src="https://i.ibb.co/CK79C6K/express5.png" alt="express5" border="0"></a>

<a href="https://ibb.co/x7QStVV"><img src="https://i.ibb.co/crdcSzz/express6.png" alt="express6" border="0"></a>

6. Click on the "Send" button

<a href="https://ibb.co/MkgDy4S"><img src="https://i.ibb.co/VYLW0Z9/express7.png" alt="express7" border="0"></a>

7. You'll see a status code **"403:Forbidden"**, which means the HTTP request was not accepted

<a href="https://ibb.co/nLc2c9q"><img src="https://i.ibb.co/71WcWPx/express9.png" alt="express9" border="0"></a>

## Checking HTTP request

1. After Sending the request, go back to http://127.0.0.1:8000/posts. 

<a href="https://ibb.co/Drv5rZ5"><img src="https://i.ibb.co/kmwQmtQ/nocsrf2.jpg" alt="nocsrf2" border="0"></a> 

**_Now you can see the data wasn't added from the external app, which indicates the application is protected against CSRF Attacks._**

2. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_2a. Expand "**blog.**"_

_2b. Expand "**blog_express.**"_

_2c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/F8VbXG9/express2.png" alt="express2" border="0"></a>

<a href="https://imgbb.com/"><img src="https://i.ibb.co/1XGv3zS/nocsrf3.jpg" alt="nocsrf3" border="0"></a>

**_With this project, you avoided that unknown or unauthorized programs could make a POST petition to the application._**

## Applied Code to Protection

ExpressJS doesn't use to come with automatical protection against CSRF attacks but offers libraries for that like [csurf](https://www.npmjs.com/package/csurf).

<a href="https://ibb.co/CvLvfYJ"><img src="https://i.ibb.co/P4k4dPT/expressprotection1.png" alt="expressprotection1" border="0"></a>

After installing all necessary packages (csurf, Cookie-parser), we import cookie-parser to the app.ts.

<a href="https://ibb.co/fM7GJMy"><img src="https://i.ibb.co/NxznRxJ/expressprotection2.png" alt="expressprotection2" border="0"></a>

Next, we imported csurf, activated the cookie in the project's routes(index.ts), and passed it to the ones we want to protect ("posts" and "/posts/save").

<a href="https://ibb.co/hX5qbYC"><img src="https://i.ibb.co/q0GZKJx/expressprotection3.png" alt="expressprotection3" border="0"></a>

In PostController we are using csrfToken() to create an access token to add information to this project in this user's session.

<a href="https://ibb.co/XtZNXmf"><img src="https://i.ibb.co/w4N3yDZ/expressprotection4.png" alt="expressprotection4" border="0"></a>

Finally, we sent the token to the view to validate if the Token exists and is valid.

<a href="https://ibb.co/b6Z6ycz"><img src="https://i.ibb.co/Prnrbqw/expressprotection5.png" alt="expressprotection5" border="0"></a>


Welcome to the # sociallogin wiki!
I created this to make facebook login easy on c# websites. I have tried this on webforms. You get user details like Id, Email, Name, First Name, Last Name ,Gender, Birthday with just very lines. <br>
Steps- <br>
Step 1) Please add Facebook secret, Redirect URI, Client/app Id, scope to the web config.
<br> Add keys "fbsecret" for secret, "fbscope" for scope. Keep scope as "public_profile,email" as it only fetches these details, "fbredirecturi" for redirect URl, "fbappid" for client/app ID
![Web config](https://github.com/odd2b1/sociallogin/blob/main/images/1.png)
<br>
Step2) Add facebook login button on page.
![Login Button](https://github.com/odd2b1/sociallogin/blob/main/images/2.png)
<br>
Step 3) Onclick it should Redirect to facebookauth.loginpopup(). Don't Forget to add reference (using sociallogin)
![](https://github.com/odd2b1/sociallogin/blob/main/images/3.png)
Step 4) Add the redirect page and check if querystring code exists, If exists then proceed to get the user details. 
<br>
Call the function facebookauth.verifyauth(code) and save it to variable. Now check if the result is success or error;
If success fetch the details(show or add the details to db as per your requirements) or if error call variable.showerror.error.message. 
![](https://github.com/odd2b1/sociallogin/blob/main/images/4.png)
Step 5) Examples PICS
![](https://github.com/odd2b1/sociallogin/blob/main/images/5.png)

Step 6) 
![](https://github.com/odd2b1/sociallogin/blob/main/images/6.png)

Step 7) 
![](https://github.com/odd2b1/sociallogin/blob/main/images/7.png)

Step 8) 
![](https://github.com/odd2b1/sociallogin/blob/main/images/8.png)

Step 9) 
![](https://github.com/odd2b1/sociallogin/blob/main/images/9.png)
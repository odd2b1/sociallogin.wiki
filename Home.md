Welcome to the # sociallogin wiki!
I created this to make facebook login easy on c# websites. I have tried this on webforms. You get user details like Id, Email, Name, First Name, Last Name ,Gender, Birthday with just very lines. <br>
Steps- <br>
Step 1) Please add Facebook secret, Redirect URI, Client/app Id, scope to the web config.
<add key="fbsecret" value="yoursecretkey" /> <br>
<add key="fbscope" value="public_profile,email" /> (Keep it public_profile,email as it only fetches these details) <br>   
<add key="fbredirecturi" value="your redirect url like for eg. http://localhost:57334/verify.aspx" /> <br>
<add key="fbappid" value="yourappid" /> <br>
![Web config](https://github.com/odd2b1/sociallogin/blob/main/images/1.png)
<br>
Step2) Add facebook login button on page.
![Login Button](https://github.com/odd2b1/sociallogin/blob/main/images/2.png)
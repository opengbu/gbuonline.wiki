##  **Steps to login and get back to current page**
1. Activate session library in your controller (or add in config if you need it in all pages) <br />
2. $this->session->set_userdata("redirect_back",1);<br />
3. $this->session->set_userdata("redirect_back_url",   "URL_OF_PAGE_AFTER_LOGIN" );<br />
4. Redirect to users directory. (Something like base_url(users)<br />
<br />

##  **Getting login details/status**<br />
1. Activate session library in your controller (or add in config if you need it in all pages)<br />
2. To get value of a session variable use $this->session->userdata("variable_name");<br />
3. These values are set after login (otherwise session variables wont exist)<br />
<br />
`loggedin :1 (to check if logged in)`<br />
`user_name: user name`<br />
`type:`<br />
`admin :(us) - create/modify schools,events,other users and APPROVE blogs.`<br />
`user :general users - can add events.`<br />
`student :can register hostel complaints and post blogs which will be approved by admin. (Cannot see admin panel at all).`
<br />

***

**New user types can be created if anyone needs them.**<br />
**After activating session library we can use this code directly in our views**
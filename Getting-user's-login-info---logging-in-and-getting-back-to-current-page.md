# **Steps to login and get back to current page**
1) Activate session library in your controller (or add in config if you need it in all pages) <br />
2) $this->session->set_userdata("redirect_back",1);<br />
3) $this->session->set_userdata("redirect_back_url",   "URL_OF_PAGE_AFTER_LOGIN" );<br />
4) Redirect to users directory. (Something like base_url(users)<br />
<br />
# **checking login details**<br />
1) Activate session library in your controller (or add in config if you need it in all pages)<br />
2) To get value of a session variable use $this->session->userdata("variable_name");<br />
3) These values are set after login (otherwise session variables wont exist)<br />

`loggedin :1 (to check if logged in)`
`user_name: user name`
`type:`
`admin :(us) - create/modify schools,events,other users and APPROVE blogs.`
`user :general users - can add events.`
`student :can register hostel complaints and post blogs which will be approved by admin. (Cannot see admin panel at all).`

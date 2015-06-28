# **Steps to login and get back to current page**
1) Activate session library in your controller (or add in config if you need it in all pages)
2) $this->session->set_userdata("redirect_back",1);
3) $this->session->set_userdata("redirect_back_url",   "URL_OF_PAGE_AFTER_LOGIN" );
4) Redirect to users directory. (Something like base_url(users)

# **checking login details**
1) Activate session library in your controller (or add in config if you need it in all pages)
2) To get value of a session variable use $this->session->userdata("variable_name");
3) These values are set after login (otherwise session variables wont exist)

loggedin :1 (to check if logged in)
user_name: user name
type:
admin :(us) - create/modify schools,events,other users and APPROVE blogs.
user :general users - can add events.
student :can register hostel complaints and post blogs which will be approved by admin. (Cannot see admin panel at all).

# Welcome to the moodle-local_vmchat wiki!

**This is an Local (General) plugin for Moodle.**
It adds a footer chat bar at your site. Users will be able to chat with each other.

***

![Footer Chat](https://www.vidyamantra.com/github/chat.png)
### Vmchat module installed in Moodle.

***

![Footer Chat](https://www.vidyamantra.com/github/chatuser.png)
### Chatting with user in Moodle.

***

![Footer Chat](https://www.vidyamantra.com/github/chatroom.png)
### Chatting with everyone.

***

### Performance is real beauty of this project. 
It has almost no overhead on Moodle server but rather uses Vidya Mantra servers secured with SSL certificate for it's operation.

### Dependencies
[GetKey Local](https://github.com/vidyamantra/moodle-local_getkey) is required to register API Key with Vidya Mantra Server.

### Installation in Moodle

1. getkey module must be installed under local folder.
2. Unzip the archive file and place the vmchat folder in local folder of Moodle.
3. Go to Site Administration > GetKey and register for API Key.
4. To enable vmchat go to Site Administration > vmchat and enable it.
![vmchat](https://www.vidyamantra.com/github/enable_chat.png)
5. Logout and then login again.
6. You should now see footer chat on your Moodle.

### Warning
App needs non-private mode browsing to work.
If using iPhone, iPad, or iPod touch turn Private Browsing off on your device.

### Troubleshooting

1. Go to Adminstration > Vm Chat or directly go to URL http://yourwebsite.com/moodle/local/vmchat/index.php
2. There are two options in "How to deal with jQuery" dropdown, try changing option and see if it works with current theme.
3. Clear all cache from Moodle and browser and logout-login from Moodle and see final results.

If problem persists, send an email to support@vidyamantra.com with screenshots.
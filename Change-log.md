### 2.1 (Build: 2016090700)
* Bug fixing for report download

### 2.0 (Build: 2016082900)
* AMD support added to fix jQuery conflict with themes ([issue #8](https://github.com/vidyamantra/moodle-local_vmchat/issues/8))
* In ipad, Private chat window reset to blank on page refresh has been fixed ([issue #6] (https://github.com/vidyamantra/moodle-local_vmchat/issues/6))
* Used Moodle jQuery
* Removed jQuery setting
* Removed code embedding in additional html header
* Moodle hook is used to embed code in pages

### 1.2.4 (Build: 2015082500)
* Version update bug fix
* NodeServer Support added
* iPad, iPhone bug fixing

### 1.2.3 (Build: 2015082500)
* PostgreSQL bug fixed

### 1.2.2 (Build: 2014111300)
* New setting added to resolve jQuery confliction(in some themes)
* Js file directly included in header to avoid delay in lodaing
* Include.js file removed

### 1.2.1 (Build: 2014110500)
* If Api key missing and vmchat is enable, authentication error msg display. In that case, We check key and disable vmchat and delete addition html header content due to unavailability of key. Hence error msg disappear. 

### 1.2 (Build: 2014102900)
* JQuery handling - Initially jQuery is directly included in Moodle header. Now code will check existence of jQuery, if require then only included. 
* Tooltip added for close and expand button
* Correction of spelling mistake
* Image updated
* fixed bug - display list box gives js error on click when only one user (v 1.1 #6)
* Cookie deleted on logout.


### 1.1 (Build: 2014081400)
* Added Binary support
* On new message arrival common chat box highlighting instead of jump.

### 1.0.3 (Build: 2013051400)
* Display a footer bar for chat only for logged-in users.
* User can close this bar to exit himself from chat.
* Display list of current Logged in users in 'Online users' box.
* By clicking on name of users, one can chat with that user individually.
* Chat with all active users can be done in 'chatroom', available on left of the bar.
* Site admin can enable/disable vmchat from setting page. 
# POLARIS _back-end_ Documentation
***
### Installation(After Pulling)
> _install [composer](https://getcomposer.org/) first in case you haven't install it yet_
* After you pulling the project to your machine, **_go to the project folder where you keep the project_**.
* Open terminal or _cmd_ or something like that, then type `cp .env.example .env`
* Open .env file
* Change the setting like this below code
> `DB_DATABASE=polaris`

> _if you haven't create the database yet, create one :)_
* Open terminal or _cmd_, then type `php artisan install`
* then `php artisan migrate`
* `composer require tymon/jwt-auth`
* `composer require fruitcake/laravel-cors`

#  LIST API
### * Login
* url : http://localhost:8000/api/v1/user/login

* method : **POST**

* param : **[email], [password]**


### * Register
* url : http://localhost:8000/api/v1/user/register

* method : **POST**

* param : **[name], [email], [password]**

> From now on, the API is protected by jwt-auth, to access this you need to fill the authorization with bearer token that given in login API

### * View User
* url : http://localhost:8000/api/v1/user/{id}

* method : **GET**

### * Create Post

* url : http://localhost:8000/api/v1/post/register

* method : **POST**

* param : **[title], [photo], [location], [place_name], [description], [transportation], [demography], [user_id]**

> In front end, before retrieve transportation and demography, you should use `unserialize` example, `unserialize($item->transportation)`

### * Get All Post
* url : http://localhost:8000/api/v1/post

* method : **GET/HEAD**

## * View Post
* url : http://localhost:8000/api/v1/post/{id}

* method : **GET**

### * Edit Post
* url : http://localhost:8000/api/v1/post/{id}

* method : **PUT/PATCH**

* param : **[title], [photo], [location], [place_name], [description], [transportation], [demography], [user_id]**

> For using this API, use method POST also use the hidden input for `name=_method value=PATCH`

### * Delete Post
* url : http://localhost:8000/api/v1/post/{id}

* method : **DELETE**

> For using this API, use method POST also use the hidden input for `name=_method value=DELETE`

### * Report Post
* url : http://localhost:8000/api/v1/post/report

* method : **POST**

* param : ** [from], [post_id], [reason], [description] **

### * Report Post
* url : http://localhost:8000/api/v1/user/report

* method : **POST**

* param : ** [from], [user_id], [reason], [description] **

### * Edit Profile
* url : http://localhost:8000/api/v1/user/{id}

* method : **PUT/PATCH**

* param : ** [name], [email], [password], [profile_image] **

> For using this API, use method POST also use the hidden input for `name=_method value=PATCH`

### * Get The Contact
* url : http://localhost:8000/api/v1/user/chat/contact

* method : **GET/HEAD**

### * Send Chat
* url : http://localhost:8000/api/v1/user/conversation

* method : **POST**

* param : ** [from], [to], [text] **

### * Receive Chat
* url : http://localhost:8000/api/v1/user/conversation/{id}

* method : **GET/HEAD**

### * Delete History Chat
* url : http://localhost:8000/api/v1/user/conversation/d/{id}

* method : **DELETE**

> For using this API, use method POST also use the hidden input for `name=_method value=DELETE`

### * Delete Message
* url : http://localhost:8000/api/v1/user/conversation/{id}

* method : **DELETE**

> For using this API, use method POST also use the hidden input for `name=_method value=DELETE`

### * Search Post
* url : http://localhost:8000/post/s

* method : **POST**

* param : ** [search] **
### * Search User
* url : http://localhost:8000/user/s

* method : **POST**

* param : ** [name] **

### * Following
* url : http://localhost:8000/api/v1/user/follow

* method : **POST**

* param : ** [follower], [following] **

### * Unfollow
* url : http://localhost:8000/user/conversation/d/{id}

* method : **DELETE**

> For using this API, use method POST also use the hidden input for `name=_method value=DELETE`

### * View Following and Follower
* url : http://localhost:8000/api/v1/user/follow

* method : **GET/HEAD**

> _If you have a question about the API you can mail me at : reichan.muhammad@gmail.com or DM me at instagram : @reichanm. Thank you for reading this, goodluck_ -Kiichun
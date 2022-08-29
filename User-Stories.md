# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on a position near `Signup` and `Login` features to allow me to visit the site as a guest without signing up or logging in.
  * When I'm in the user form page and wanting to login as a demo user:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Servers

### READ all servers I joined in
* As a logged user, I want to see the list of servers I'm in
	* While on my main page:
		* I can choose any server and see the information of it
			* So that I can do the following things to one server

### READ all members in a server

* As a logged in user, I want to see the other users in the server I'm in
	* While on the page of a server:
		* I can see the member list of a server.
			* So that I'll know who may see my channel messages, and who I can send direct messages.

### CREATE a server
* As a logged in user, I want to be able to create a user
	* While in my main page:
		* I can create a server by giving a name of it
			* Then I'll be the owner of the server

### UPDATE a server
* As a logged in user, I want to be able to update a server
	* While in my server page:
		* I can choose a server and click the edit button
			* Then I'll be able to change the information of the server

### DELETE a server
* As a logged in user, I want to be able to delete a server I own
	* While in my server page:
		* I can choose a server and click the delete button
			* Then I'll be able to delete the server, along with (cascaded) with channels & messages, and no members will see this server again

## Channels

### READ all channels in a server
* As a logged in member of a server, I want to see the channel list of a server
	* While on my server information page:
		* I'm able to see the channel list in the server
			* So that I'm able to choose the channel I want to send a message

### CREATE a channel in a server
* As a logged in user and the owner of a server, I want to be able to create a channel to a server
	* While on my server information page:
		* I can click "create a channel" to add a channel to a server
			* So that members can send channel messages in it.

### UPDATE a channel in a server
* As a logged in user and the owner of a server, I want to be able to update any channel information in a server
	* While on my server's channel information page:
		* I can click "edit channel" to change its information
			* So that the information of the channel is updated by me

### DELETE a channel in a server
* As a logged in user and the owner of the server, I want to be able to delete a channel in my server
	* While on my server's channel infomation page:
		* I can click "delete chanel" to delete it
			* So that all the messages will be deleted along with the channel

## Channel Messages
 
### READ all messages in a channel
* As a member of the server, I want to be able to get all the messages of a channel
	* While on the channel page
		* I'll be able to see the messages in the channel
			* So I can be prepared to join it

### CREATE a message to a channel
* As a member of the server, I want to be able to send a message to a specific channel
	* While I'm on the channel page
		* I'll be able to send a message to a channel
			* So I'm interacting with everyone in the channel

### UPDATE a message in a channel
* As a member of the server, I want to be able to edit a message I sent
	* While I'm on the channel page
		* I'll be able to click the edit button of my message
			* So that I can change my message like, remove part of the message, or fix a typo etc.

### DELETE a message in a channel
* As a member of the server, I want to be able to delete a message
	* While I'm on the channel page
		* I'll be able to delete the message I sent
			* So that I can remove a whole message I don't wanna show any more.



## Direct Messages (`NOT MVP`)

### READ the list of users interacted with me
* As a logged in user, I want to be able to see all the users interacted with me
	* While on my main page
		* I'll be able to see a list of the users communicated with me directly
			* So I can reply or go for a further communication

### READ all messages between another user
* As a logged in user, I want to be able to get all the messages between another user and me
	* While on the direct message page
		* I'll be able to see the private messages between another user and me
			* So I can see what we sent to each other

### CREATE a message between another user
* As a logged in user, I want to be able to send a message to a specific user
	* While I'm on the direct message page
		* I'll be able to send a message to a user
			* So the message is pravite between us (if they don't show it to others)

### UPDATE a message I sent to another user
* As a logged in user, I want to be able to edit a message I sent to another one
	* While I'm on the direct message page
		* I'll be able to click the edit button of my message
			* So that I can change my message like, remove part of the message, or fix a typo etc.

### DELETE a message in a channel
* As a logged in user, I want to be able to delete a message I sent to another one
	* While I'm on the direct message page
		* I'll be able to delete the message I sent to another user
			* So that I can remove a whole message I don't wanna show any more.
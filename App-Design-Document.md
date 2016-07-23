## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Touch randomly selects contacts for users. After a contact has been selected, the user can send a cute personalized message to the contact, rechoose for a new random contact, or send no message at all. It solves the pain point of trying to keep in touch with all of one's contacts, be it distant friends or far away relatives.

#### Audience
The app is targeting people who are teenagers and young adults, looking for ways to connect with all their contacts. These people are generally social and extroverted, as they want to find ways to keep in touch with friends. They have limited free time and would use Touch for a quick minute whenever they get a notification.

#### Experience
A user will open this app after being alerted that a random contact has been selected. The user will then choose to either communicate with this contact or to not. The benefit of using Touch is that the user will have connected with someone they might normally not think of connecting with. It will make keeping in touch much easier. Throughout the whole experience, a user should feel good about themselves as they have simply let another person know that they're thinking of them.

As a normal user, I want to be able to notify a random friend every so often, so that I am keeping in touch with all my contacts.

As a powerful user, I want to be able send several messages a day to random friends, so that I can constantly talk to all my contacts.

Apps that have similar look/feel to what I want for Touch are Yo and Facebook Messenger.

[Back to top ^](#)

---

### Technical

#### Screens
* Login/Signup screen
* Preferences screen
* Updates screen
* Send a message screen
* Choose a message screen

#### External services
* I will need to use Parse to store messages and users.

#### Views, View Controllers, and other Classes
* Views
  * ContactTableViewCell - controls cell that displays a contact
  * InboxTableViewCell - controls cell that displays an update
  * MessageChoiceCollectionViewCell - controls cell that displays a message choice
* View Controllers
  * FriendListViewController - controls friend list screen
  * SettingsViewController - controls preferences screen
  * InboxViewController - controls updates screen
  * SendMessageViewController - controls send message screen
  * ChooseMessageViewController - controls choose message screen
* Other Classes
  * ErrorHandler - controls all error handling
  * LoginHelper - controls logins and signups
  * ParseHelper - controls all communication with the Parse server
  * ContactsHelper - controls all communication with contacts library
  * MessagesHelper - opens up messages page
  * NotificationsHelper - launches notifications
  * AppDelegate - controls app lifecycle (whether to display login/signup screen or go into user's account)
  * Contact - models CNContact class

#### Data models
* User
* Message
* Thank

[Back to top ^](#)

---

### MVP Milestones

* Paper prototype - 1
* Set up Parse server - 1
* Add login/signup screen and functionality - 1
* Set up storyboard and basic Swift classes - 2
* Access contacts and display them on friend list - 1
* Enable sending messages feature - 2
* Enable displaying messages sent to logged in user feature - 1
* Enable message choices feature - 2
* Local notifications
* Add thank feature - 2
* Parse Push notifications - 4
* Spin wheel - 2
* Message design - 2

#### Week 1
_planing your app_
* Paper Prototype

#### Week 2
_finishing a usable build_
* Set up Parse server
* Add login/signup screen and functionality 
* Set up storyboard and basic Swift classes
* Access contacts and display them on friend list

#### Week 3
* Enable sending messages feature
* Enable displaying messages sent to logged in user feature
* Local notifications
* Enable message choices feature
* Add functionality to preferences screen
* Parse Push

#### Week 4
* Thanks feature
* Parse Push cont'd
* Spin wheel
* Message design

[Back to top ^](#)
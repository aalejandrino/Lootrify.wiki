## Contents
* [Navigation Bar (logged out)](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#navbar-logged-out)
* [Navigation Bar (logged in)](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#navbar-logged-in)
* [Friending](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#friending) (MVP)
* [Creating New Groups](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#creating-new-groups) (MVP bonus)
* [Creating a Bill](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#creating-a-bill) (MVP)
* [Transaction and Action History](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#transaction-and-action-history) (MVP)
* [Transaction Detail and Comments](https://github.com/AdoboFrenzy/Lootrify/wiki/Component-Hierarchy-with-Wireframes#transaction-detail-and-comments) (MVP)
* Fake Checkout? (MVP bonus)

## Component Hierarchy

* <code>Root</code>
  * <code>App</code>
    * <code>NavBar</code>
    * <code>MainPage</code>
    * <code>Footer</code>

## NavBar (Logged Out)
* Components:
  * <code>Logo and Application Name</code> on top left (clicking this will take user back to login page)
  * <code>Sign in and Sign Up buttons</code> on top right
  * <code>Demo log in</code> button at the bottom for users to experience the app without the need to sign up.
![](https://s6.postimg.cc/dqjajjo69/Lootrify_Login.jpg)
![](https://s6.postimg.cc/h4wvlyws1/Lootrify_Login2.jpg)
![](https://s6.postimg.cc/x0zhu96up/Lootrify_SIgn_Up.jpg)


## NavBar (logged in) - 
* Components:
  * Logo and Application Name on top left (clicking this will take user back to user dashboard)
  * Left sidebar
    * shows dashboard and recent activities buttons, all expenses, groups, friends.
  * User name on top right
    * clicking this will open a dropdown menu (your account, create a group, calculators, log out)

![](https://s6.postimg.cc/elf0x8xzl/Lootrify_Dashboard.jpg)
* Clicking on a left sidebar element will highlight it and update the center of the page accordingly.

### Friending:
* A new form shows up when clicking on "Friends (+)"
![](https://s6.postimg.cc/wmbnhs2wx/Lootrify_Find_Friends.jpg)

### Creating New Groups:
* A new group page shows up
![](https://s6.postimg.cc/s2zew4fup/Lootrify_Add_Group.jpg)

### Creating a Bill:
* Clicking on the "Add Bill" button opens up forms:
![](https://s6.postimg.cc/qy17w50ap/Lootrify_Add_Bill.jpg)

### Transaction and Action History:
* Clicking on "Recent Activities" show your all your recent actions (including transactions, adding a friend, creating a group, creating a bill)
* Clicking on a specific friend on the left will show your your transaction history with that person.
![](https://s6.postimg.cc/z5juvuo29/Lootrify_Activities.jpg)
![](https://s6.postimg.cc/h0q73das1/Lootrify_Friend_Status.jpg)

### Transaction Detail and Comments
* Clicking on a specific transaction will show more detail as well as member comments.
![](https://s6.postimg.cc/504r2hqgx/Lootrify_Transaction_Status.jpg)
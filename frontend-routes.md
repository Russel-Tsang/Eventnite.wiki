* Root
  * App
    * NavBar
    * Main
    * Footer

Routes that will render components between Navbar and Footer
* /
  * SplashPage
* /login
  * SessionForm
* /signup
  * SessionForm
* /index
  * EventIndex
  * EventIndexItem
* /users/:userId
  * ProfileComponent
  * EventIndex
  * EventIndexItem
* /events/new
  * EventForm
* /events/:eventId
  * EventShow
* /events/:eventId/edit
  * EventForm
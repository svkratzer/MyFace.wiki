## Top-Level Components
* `Root` (Hooks onto DOM)
  * `App`
    * `Header`(Changes based on whether user is logged in)
    * `Main` (Renders all the other content)

## Frontend Routes
* `/`
  * `Splash`
* `/signup`
  * `SignupForm`
* `/login`
  * `SessionForm`
* `/home`
    * `Profile`
    * `NewsFeed`
* `/profile/:user_id`
  * `Profile`
  * `Wall`


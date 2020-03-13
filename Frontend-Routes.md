Components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)

The following routes, defined in `App`, render components that take up the full page:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `UserForm`

The following routes, defined in `App`, render components between `NavBar` and `Footer`:

* `/home`
  * `CheckinIndex`
    * `Checkin`s
* `/users/:id`
  * `ProfileComponent`
  * `CheckinIndex`
    * `Checkin`s
* `/breweries/`
  * `BreweryIndex`
    * `Brewery`s
* `/breweries/:id`
  * `Brewery`
  * `BeerIndex`
    * `Beer`s
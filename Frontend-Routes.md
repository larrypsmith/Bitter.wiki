Components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, render components between `NavBar` and `Footer`:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `UserForm`
* `/feed`
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/users/:id`
  * `ProfileComponent`
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/breweries/`
  * `BreweryIndex`
    * `BreweryIndexItem`
* `/breweries/:id`
  * `BreweryComponent`
  * `BeerIndex`
    * `BeerIndexItem`
* `/checkins/new`
  * `CheckinForm`
* `/checkins/:id`
  * `CheckinShow`
* `/checkins/:id/edit`
  * `CheckinForm`






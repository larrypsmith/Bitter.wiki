Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `UserForm`
* `/feed`
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `CheckinIndex`
    * `CheckinIndexItem`
* `/checkins/new`
  * `CheckinForm`
* `/checkins/:checkinId`
  * `CheckinShow`
* `/checkins/:checkinId/edit`
  * `CheckinForm`






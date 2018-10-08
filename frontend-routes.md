* `Root`
    * `App`
      * `NavBar (w/search)`
      * (main component goes here)
      * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `SessionForm(signup)`
* `/login`
  * `SessionForm(login)`
* `/feed`
  * `GalleryComponent`
* `/users/:userId`
  * `ProfileComponent`
  * `BoardsComponent`
  * `CreateBoardComponent`
    * `BoardForm`
  * `DeleteBoardComponent`
    * `DeleteBoardForm`
* `/boards/:userId`
  * `BoardShow`
* `/pins/:pinId`
  * `PinShow`
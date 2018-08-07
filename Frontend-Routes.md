# FRONTEND ROUTES

Components will be arranged as follows:

- Root
  - App
    - NavBar
    - SearchBar
    - Main
    - Footer

Routes, defined in App, for main content area:

- `/`
  - `ListingIndex`
    - `ListingIndexItem`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/users/:userID`
  - `ProfileComponent`
  - `ListingIndex`
    - `ListingIndexItem`
- `/listings/new`
  - `ListingForm`
- `/listings/:listingID`
  - `ListingShow`
- `/listings/:listingID/edit`
  - `ListingForm`

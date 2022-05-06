# Frontend Routes

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `ListingIndex`
    + `ListingIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `ListingIndex`
    + `ListingIndexItem`
+ `/listings/new`
  + `ListingsForm`
+ `/listings/:listingId`
  + `ListingShow`
+ `/listings/:listingId/edit`
  + `ListingForm`
+ `/reservations/new`
  + `ListingForm`
+ `/reservation/:reservationId`
  + `ReservationShow`
+ `/reservations/:reservationId/edit`
  + `ReservationForm`
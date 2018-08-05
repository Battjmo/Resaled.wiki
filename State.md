```Js
{
  Entities:
    Users: {
    1: {
      id: 1
      username: "RogerDaltrey",
      email: "teenageWasteland@who.co.uk",
      imageUrl: https://upload.wikimedia.org/wikipedia/en/thumb/9/94/Roger_daltrey_solo_cover.jpg/220px-Roger_daltrey_solo_cover.jpg
      password_digest: "DLSKHFPIOU",
      session_token: "3458790wefghouis"
    }
    2: {
      id: 2
      username: "GregAllman"
      email: "iheartmelissa@allmanbros.com"
      imageUrl: https://upload.wikimedia.org/wikipedia/commons/thumb/6/6f/Gregg_Allman_1975.JPG/220px-Gregg_Allman_1975.JPG
      password_digest: "vno249875",
      session_token: "13409587ghadfgnj"
    }
  },
  Listings: {
    1: {
      id: 1,
      user_id: 1,
      title: "Tight Torn Denim Shirt",
      price: 200,
      brand: "Vivienne Westwood",
      Description: "Too tight to button, too rad to throw away",
      size: "S",
      imageUrl: http://mediaus.topshop.com/wcsstore/TopShopUS/images/catalog/TS26E26LMDT_Zoom_F_1.jpg
    }
    2: {
      id: 1,
      user_id: 2,
      title: "Brown Leather Blazer",
      price: 500,
      brand: "Untagged",
      Description: "Purhcased in 1975 from an acid dealer dressed like a monk. Just the right amount of medieval peasant flair.",
      size: "S",
      imageUrl:http://i.dlisted.com/wp-content/uploads/2017/05/unnamed-1-500x566.jpg
    }
    3: {
      id: 1,
      user_id: 1,
      title: "Striped Kerchief",
      price: 50,
      brand: "Burberry",
      Description: "Somewhere between a scarf and a tie, totally inappropriate for situations meriting either.",
      size: "S",
      imageUrl: https://img.ltwebstatic.com/images2_pi/2018/06/06/15282551462638313637_thumbnail_1200x.webp
    }
  },
  Likes: {
      1: {
        id: 1,
        user_id: 1,
        listing_id: 2
      }
      2: {
        id: 2,
        user_id: 2,
        listing_id: 1
      }
  },
  Comments: {
      1: {
      id: 1,
      userId: 1,
      listingId: 2,
      body: "Go back to the farm ya damn hippie."
      }
      2: {
      id: 2,
      userId: 2,
      listingId: 3,
      body: "Seriously, who the hell wears a kerchief?"
    }
  },
  ui: {
    login: modal
  },
  errors: {
    login: ["Invalid username or password"],
    newListingForm: ["Please fill out all required fields"]
    comment: ["Must be signed in to comment"]
    purchase: ["Must be signed in to purchase"]
  },
  session: { currentUserId: 2 }
}

```

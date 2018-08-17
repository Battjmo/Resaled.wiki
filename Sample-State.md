```Js
{
  Entities:
    Users: {
    1: {
      id: 1
      username: "RogerDaltrey",
      email: "teenageWasteland@who.co.uk",
      height: 70,
      weight: 130,
      country: United Kingdom,
      password_digest: "DLSKHFPIOU",
      session_token: "3458790wefghouis"
    }
    2: {
      id: 2
      username: "GregAllman"
      email: "iheartmelissa@allmanbros.com"
      height: 70,
      weight: 130,
      country: United Kingdom,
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
  }, {
    login: modal
  },
  errors: {
    login: ["Invalid username or password"],
    newListingForm: ["Please fill out all required fields"],
    userErrors: ["Please fill out all required fields"]
  },
  session: { currentUserId: 2 }
}

```

https://boba-buzz.onrender.com/api/docs

```{
  "/": [
    [
      "GET"
    ],
    "\n    This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests\n    "
  ],
  "/<path:path>": [
    [
      "GET"
    ],
    "\n    This route will direct to the public directory in our\n    react builds in the production environment for favicon\n    or index.html requests\n    "
  ],
  "/api/auth/": [
    [
      "GET"
    ],
    "\n    Authenticates a user.\n    "
  ],
  "/api/auth/login": [
    [
      "POST"
    ],
    "\n    Logs a user in\n    "
  ],
  "/api/auth/logout": [
    [
      "GET"
    ],
    "\n    Logs a user out\n    "
  ],
  "/api/auth/signup": [
    [
      "POST"
    ],
    "\n    Creates a new user and logs them in\n    "
  ],
  "/api/auth/unauthorized": [
    [
      "GET"
    ],
    "\n    Returns unauthorized JSON when flask-login authentication fails\n    "
  ],
  "/api/businesses/": [
    [
      "POST"
    ],
    "\n    Route to create a new business\n    "
  ],
  "/api/businesses/<int:businessId>": [
    [
      "POST"
    ],
    "\n    Route to create a new review by businessId\n    "
  ],
  "/api/businesses/<int:businessId>/createFeaturedItem": [
    [
      "POST"
    ],
    "\n  Route to create a featured item\n  "
  ],
  "/api/businesses/<int:businessId>/featuredItems": [
    [
      "GET"
    ],
    "\n  Gets all featured items for a specific business\n  "
  ],
  "/api/businesses/<int:businessId>/reviews": [
    [
      "GET"
    ],
    "\n    Get all reviews by businessId and return businesses dictionary\n    "
  ],
  "/api/businesses/<int:id>": [
    [
      "GET"
    ],
    "\n    Get business by business id\n    "
  ],
  "/api/businesses/current": [
    [
      "GET"
    ],
    "\n    Get owned businesses by current user and return businesses dictionary\n    "
  ],
  "/api/docs": [
    [
      "GET"
    ],
    "\n    Returns all API routes and their doc strings\n    "
  ],
  "/api/featuredItems/<int:featuredItemId>": [
    [
      "DELETE"
    ],
    "\n  Route to delete a featured item and associated S3 files\n  "
  ],
  "/api/featuredItems/<int:featuredItemId>/edit": [
    [
      "PUT"
    ],
    "\n  Route to update a featured item\n  "
  ],
  "/api/get_api_key": [
    [
      "GET"
    ],
    "\n    Route to serve the API key to the frontend\n    "
  ],
  "/api/reviews/<int:reviewId>": [
    [
      "DELETE"
    ],
    "\n    Route to delete a review\n    "
  ],
  "/api/reviews/current": [
    [
      "GET"
    ],
    "\n    Get owned reviews by current user and return reviews dictionary\n    "
  ],
  "/api/users/": [
    [
      "GET"
    ],
    "\n    Query for all users and returns them in a list of user dictionaries\n    "
  ],
  "/api/users/<int:id>": [
    [
      "GET"
    ],
    "\n    Query for a user by id and returns that user in a dictionary\n    "
  ]
}```
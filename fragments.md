## Fragments

In the `Fragments` folder inside the `android` folder, there is a single file called `ContributorFragment`, which is related to the Contributors page. Some parts of that page are repeated, so we use a fragment for each user's info. The fragment uses some helper functions to:

1. Create a new view if called and show some data.
2. Open a web browser page to GitHub, LinkedIn, or other pages as needed.
3. Inflate the user's data into the created view.

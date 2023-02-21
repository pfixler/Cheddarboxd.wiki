## Users
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying a splash page.
      * So that I can easily log out to keep my information secure.

## Reviews

### Create Reviews
* As a logged in user, I want to be able to create new reviews.
  * When I'm on the `/movie/movieId` page:
    * I want to be able to enter date watched, review content, rating, and like status.
### Read Reviews
* As a logged in user, I want to be able to view reviews made by users.
  * When I'm on the `/userId/reviews` page:
    * I want to be able to view reviews made by a user.
  * When I'm on the `/movie/movieId` page:
    * I want to be able to view reviews made about a movie.
### Update Reviews
* As a logged in user, I want to be able to edit my reviews.
  * When I'm on the `/movie/movieId` page:
    * I want to be able to edit date watched, review content, rating, and like status.
### Delete Reviews
* As a logged in user, I want to be able to delete my reviews.
  * When I'm on the `/movie/movieId` page:
    * I want to be able to delete my review for the movie whose page I am on.

## Lists 

### Create Lists
* As a logged in user, I want to be able to create new lists.
  * When I'm on the `/list/new` page:
    * I want to be able to enter a name, description, and public/ranked list status.
### Read Lists
* As a logged in user, I want to be able to view lists made by users.
  * When I'm on the `/userId/list` page:
    * I want to be able to view list made by a user.
  * When I'm on the `/list` page:
    * I want to be able to view all lists.
  * When I'm on the `/userId/list/listId` page:
    * I want to be able to view the content of a specific list.
### Update Lists
* As a logged in user, I want to be able to edit my lists.
  * When I'm on the `/movie/:movieId` page:
    * I want to be able to add the movie whose page I am on to a list.
### Delete Lists
* As a logged in user, I want to be able to delete my lists.
  * When I'm on the `/userId/list/listId` page:
    * I want to be able to delete my list whose page I am on.

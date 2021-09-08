## Users
  ### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
    - I can log out of my account and be redirected to a page displaying my Dashboard.
      - So that I can easily log out to keep my information secure.

## Dashboard + Portfolio
### Create Portfolio and add stocks to it
* As a logged in user, I want to be able to create a new portfolio and buy stocks in them
  * When i'm on the `/home` page
    * I see a list of accounts that I can open
      * So that I can easily open an account and see the account details

### View (Read) your portfolio
* As a logged in user, I want to be able to easily see my different portfolios and buy stocks in them
  * When i'm on the `/home` page
    * I see a list of my accounts and portfolios
      * So that I can easily check an account and see the account details

### Update details about the portfolio or which stocks you own in it
* As a logged in user, I want to be able to easily buy and sell stocks in any portfolio or update details such as Employer if the account is a 401k
  * When i'm on the `/home` page
    * I see a list of my accounts and portfolios
      * So that I can easily check an account and see the account details
### Delete a portfolio (if it's empty, if not empty you need to sell all the stock in it before you can delete it)
* As a logged in user, I want to be able to delete my portfolio if it's empty
  * When i'm on the `/home` page
    * I see a list of my portfolios
      * So that I can easily delete an empty portfolio
## Asset/Stock Detail
* As either a logged in or unregistered user I can view company and stock details/history
  * When i'm on the `/stocks/:ticker` page
    * I see stock details and charts of past performance
      * So that I can easily get more information about a company
* As either a logged in user I can update a stock position
  * When i'm on the `/stocks/:ticker` page
    * I can buy or sell shares of that stock
      * So that I can easily adjust my position in the stock
## Watchlist
* As either a logged in user I can create a list of stocks i'm interested in
  * When i'm on the `/home` page
    * I can see a list of stocks that I'm tracking
      * So that I can quickly add stocks that watchlist or build a new watchlist
* As either a logged in user I can view stock lists i have created
  * When i'm on the `/home` page
    * I can view the lists of stocks
      * So that I can see all of the companies that i'm interested in
* As either a logged in user I can update/add/delete stocks to watchlists that I have created
  * When i'm on the `/home` page
    * I can modify my watchlists
      * So that I can update my lists if i'm interested in a new company
* As either a logged in user I can Delete watchlists
  * When i'm on the `/home` page
    * I can delete my watchlists
      * So that I can get rid of lists that i'm no longer interested in
## Asset/Stock Search
* As either a logged in or unregistered user I can search for stock by state
  * When i'm on the `/home` page
    * I can search for a state
      * So that I can find companies that are located by me that I want to invest in
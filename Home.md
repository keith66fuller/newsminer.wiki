Welcome to the project_2 wiki!

# Pages
## Login /public/login.html
If you aren't logged in, this is the only page you can see.  All other routes check that you are logged in before sending you the page.  If you aren't logged in, you are redirected to the login page.
### Functions
* Login with username/password
* Create account
* Forgot password

## Admin  /public/admin.html
If you are logged in as admin, this is the only page you will see.
### Functions
* List Users
* Delete User
* Create User
* Change admin password
-- Admin username ("admin") is kept in table globalSettings row **adminUsername**
-- Admin password is kept in table globalSettings row **adminPassword**

## Preferences /public/user.html
After creating an account and logging in, this is the first page you will see.  Here is where you can set up the following preferences that will be stored in your row in the 'users' table.
* change password
* select your sources from available sources
When you save your settings, you are then redirected to the main page.

## Main /public/main.html
If you have selected sources on the preferences page, this is the page you see after either having saved preferences, or have logged in.

On this page, there is always a "Query" object which is a Sequelize query that specifies the following
* Date Range - Initial value: ALL
* Sources - Initial value: The sources you selected and that are in your user profile.
* Words - Initial value: ALL words from the articles from your sources
* Authors - Intial value: ALL authors of the articles from your sources

Your initial query will be all of the articles from the sources you have selected.

When this query is POSTed to the route /api/articles, it returns a result set consisting of articles, sources, words, and authors
* article: date published, source, title, author
* sources: an array with [source, count]
* words: an array with [word, count]
* author: an array with [author, count]


# User Roles
## Anonymous User
Visit the homepage (https://webdevprojectlanparty.herokuapp.com/).  To see recipes from Edamam, search for anything.  They've got tons of them.  To see a recipe created by an OpenRecipe user (ie one of us), search "sugar" and select "Candy Skulls".  You'll see four tabs, Overview, Ingredients, Nutrition Info, and Reviews.  You will not be able to save the recipe, endorse it, or write a review without first logging in.

## Standard User
Click the login button on the navbar.  Log in as me (username=luke, password=horgan).  Again, search for any recipe.  Now, when you click on a recipe, you should be able to save it.  You should also be able to write reviews of your (my?) own.  If you click my name in the navbar, you'll wind up on the profile page, where you can see all the recipes I'e saved and created, as well as any users I'm following or who are following me.  You can click on any of those users to see their profile pages.

## Chef
Click the logout button.  Now, log in as Alice (username=alice, password=nin).  Alice is a verified chef, so she can do everything a normal user can do, but she can also ENDORSE recipes.  To endorse a recipe, just search for it and then click the endorse button (next to the save button). Now, when other users search for the same recipe, they'll see a count of its endorsements.

## Reputable User
Users gain reputation by writing reviews.  If you have written at least one review, then you will be able to make any recipe you create yourself "private".  That is, it will not show up in search results.  This change does not take effect until the next time you log in.  All the test users are reputable because they have written at least one review.

## Admin
Admin users have access to a special admin page, where they can create new users, delete existing users, or designate existing users as admins.  Visit the admin page (https://webdevprojectlanparty.herokuapp.com/admin).  The site will yell at you because you're not logged in as an admin.  Go back and log in as an admin (user=admin, password=admin).  Visit the admin page again.  You will see a list of users.  If you want to test saving/deleting, please only do so with new users you create yourself using the form at the bottom of the page.  Deleting any of the existing users will also delete their data and break the tests we've outlined.

# Use Cases
## User to User
Log in as me again (username=luke, password=horgan).  On my profile page, you'll see I'm following our admin user, and that Alice is following me.  But I'm not following Alice!  Click on Alice's username in the "Followers" box to visit her profile page.  Then click the "Follow" button.  If you return to my profile page, you'll now see that Alice is my list of followed users.


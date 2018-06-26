# Use Cases
## User to User
Log in as me again (username=luke, password=horgan).  On my profile page, you'll see I'm following our admin user, and that Alice is following me.  But I'm not following Alice!  Click on Alice's username in the "Followers" box to visit her profile page.  Then click the "Follow" button.  If you return to my profile page, you'll now see that Alice is my list of followed users.

## Searching for Domain Objects
Just visit the home page and search for anything, as before.

## More Details
Click the link for any search result.  Its blue and underlines itself when you hover and everything.

## User Views Self-associated Domain Objects 
Log in as any user.  We'll pick Alice, because Alice is cool (username=alice, password=nin).  Click her name on the navbar after logging in to go to her profile page.  There, you'll see a list of her created/saved recipes.

## User Views Self-associated Users
You're already on Alice's profile page.  You should be able to see a list of all the users she follows, as well as a list of the users who follow her (which now includes Luke).  Click on any of those users to see more information about them.

## User Creates a Recipe
And now, for the grand finale.  From Alice's profile page (assuming you're still logged in as Alice), click the "Create Recipe" button (top right corner, green).  Follow the instructions in the modal.  Be sure to give it a name.  Don't save the recipe with any empty ingredients, please.  It might cause problems.  Once you've created your recipe, you will be able to search for it just like any other.  User-created recipes are indexed by the component ingredients, not by their title.  So, if you create a recipe for Happiness that includes "delusion", search "delusion".

## Admin stuff
Log in as the admin user (username=admin, password=admin).  Then visit the admin page, as detailed in the user role Wiki page you read earlier.  Admins can create users and edit their privileges.  They can also delete users.  Please do not delete any of our test users.  Instead, create new ones and delete those.
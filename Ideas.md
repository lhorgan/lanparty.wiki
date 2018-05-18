# Chess
Chess is fun, but you need two people for optimal game play.  With enough cough syrup and a mirror, you can actually pull it off alone, but it’s just not the same.  The chess playing public has, therefore, been forced to get crafty.  Did you ever notice how tables in public parks are always stamped with checkered grids eight squares on a side?  The common narrative, that these elaborate patterns were created by strange asocial aliens, is only partially true.  In fact, they were created by chess players.

Now, think for a moment what it must be like to be a chess player.  Just imagine having to go to a park, or any other physical space, to interact with friends or to find and share information.  The presentation of the physical form is degrading, and no one should be forced to do it!  This is why we invented Google and Facebook!  But what if it’s a game of chess you desire?  What then?  The answer is Chess With Other People, the website for playing chess with other people™.

Our site will offer a veritable slew of engaging features to users, including:
* Two-player chess

Upon visiting the site, an unregistered user will be able to join a game anonymously.  If they enjoy their time playing chess with other people on Chess With Other People, they can create a free profile to save their match history, get an ELO ranking, and all do all sorts of other things that we may or may not have time to implement before June 21st!

Our target audience will be anyone who wants to play a nice, simple game of chess against another person.  The unfortunate reality is that visitors will likely skew young and male, but we will design the site to be inviting to all chess lovers.  Since we're not looking to monetize, we can forgo the intrusive ads that plague most chess sites and focus instead on engineering a site that is clean and functional.  

Our site will leverage the chessboard.js API to produce an interactive chess board on-screen.  This API will enable us to easily produce mobile-friendly chess graphics and board serializations (FEN strings).  On the back-end, in addition to true multi-player game-play, we may additionally run an open-source chess-engine like Blowfish to facilitate human-computer matches.

# Ni.Recipes
**Problem Statement:**
Have you ever wanted to be able to share recipes with your friends? How about pin recipes from both your friends and renowned chefs for later use? You may think that Pinterest and Facebook can provide this necessary feature, however, do you really want to have to sort through all the other irrelevant stuff on those sites? Of course not. The problem is that there is no designated web application that makes it easy, convenient, and fun to share, discover, and organize food recipes.

**Target Audience:**
The target audience is very broad, spanning primarily young adults and adults. This group of people is part of a more tech-savvy generation, and could find great use in a web application that provides the easy sharing and organization of recipes. Furthermore, young adults and adults tend to cook their own meals, as opposed to children and teenagers who usually don't do much of the cooking themselves. Also, the young adult and adult age group is very socially integrated, many of them using social media accounts like Facebook and Instagram; this would make the social aspect of the recipe sharing application attractive to this target audience.

**Solution Proposal:**
The proposed solution is to create web application that will be used for exploring new recipes, saving new recipes to your account for later use, organizing recipes, discovering recipes that your friends like, and sharing/recommending recipes that you've enjoyed with your friends. A user would create an account, where they would have their own profile for pinning recipes that they enjoyed, whether they are existing or new. The user would also be able to organize their recipes by categories that they create themselves, such as 'Vegan' or 'High Protein.' They would also be able to recommend recipes to their friends, who would receive a notification on their own profile. There would also be a search mechanism for discovering existing recipes from an established database of recipes. Finally, users would be able to follow their friends in order to easily navigate to their profiles to see their recommendations.

**Data Source:**
We will be using either the Edamam or the Food2Fork APIs. Both are public APIs, however they do require an API key. Both are APIs that provide a recipe search, and would provide a way for users to search on different recipes. None of the data for the existing recipes retrieved from the API would be stored in the application host database. Instead, the only recipes that are stored will be those created by the user.

# Preview Upcoming Concerts with a Playlist
Love live music? You probably already know all about concerts by your favorite bands, but what if want to explore new artists? Maybe you already use Bandsintown or Songkick to give you recommendations, but you want to make sure you're actually interested in a concert before you go, and don't have time to explore all the artists one by one. What if there was a way to listen to a lot of these new artists at once, so you can find ones you might actually like, without having to put in the effort?

Tech savvy music lovers who are always down for a concert might be interested in something that could create a playlist with all of these artists who are coming to their area. They'd most likely be on the younger side, and probably have accounts on popular streaming music sites like Spotify, and popular concert finder sites like Bandsintown. 

Upon visiting the site, an unregistered user could enter their zipcode, a mile radius, and a date range, and get an embedded, newly created Spotify playlist containing a few of the top/most recent songs from all of the artists coming to their area in that time frame. They might be able to filter the playlist by genre, as well. When they create an account, or possibly link their Spotify account, they can create more complex playlists. They can mark their interest in an upcoming concert, which would add music to a separate 'interested' playlist. They could save these playlists to their Spotify account. Depending on how difficult it would be to implement, it would be interesting to look into creating a playlist that automatically updates weekly or so based on new upcoming concerts. 

This site would use the Bandsintown API to find upcoming concerts in a users' area, and the Spotify API to create playlists, get song and artist info (genre, mood, etc). 
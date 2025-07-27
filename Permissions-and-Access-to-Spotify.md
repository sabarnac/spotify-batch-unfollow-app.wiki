### Q. Where is the access token stored?
The access token that Spotify generates to allow the app to access your account is only stored in your browser.

### Q. How long is the access token valid?
The access token is a short lived one (should only last an hour or so, after which you'll have to log back into the app again).

### Q. Where does the app run?
The whole app runs in your browser, which lets me get by with just hosting the app on GitHub.

### Q. What permissions does the app need and why?
The permissions the app requests from Spotify are called:
* **user-follow-read:** This is for being able to fetch your followed artists
* **user-follow-modify:** This is for being able to unfollow the artists you select
* **user-library-read:** This is for being able to fetch your followed shows (podcasts) and albums
* **user-library-modify:** This is for being able to unfollow the shows (podcasts) and albums you select
* **playlist-read-private:** This is for being able to fetch your created and followed playlists
    * NOTE: We currently filter out playlists returned that are owned by you, thereby only letting you select playlists you don't own to unfollow. We also do not fetch collaborative playlists
* **playlist-modify-public/playlist-modify-private:** This is for being able to unfollow the playlists you select
    * NOTE: Even for unfollowing public playlists that you follow, the `playlist-modify-private` permission is still required. I assume that's because the following of a public playlist is something that you "privately" own and, hence, requires private modification permissions.

### Q. Are there additional things the app can do with the permissions it has but doesn't?
The "user-follow-read" permission does give the app the ability to read your followed users. However, the Spotify APIs don't actually support this currently, it can only check if you've followed a specific user or not, which isn't super helpful and so is not a feature the app uses.

The "user-follow-modify" permission does let the app unfollow both users for you, but since it can't fetch your followed users that part of the feature is not used. The "user-follow-modify" also allows for following users and artists, but the app doesn't use that feature either.

The "user-library-read" permission does give the app the ability to read your saved tracks, and episodes, and check if you've saved any of those in particular. The app doesn't use any of these features.

The "user-library-modify" permission does let the app unsave/unfollow tracks, and episodes for you, but doesn't use that feature. The "user-libray-modify" also allows for saving/following shows (podcasts), albums, tracks, episodes, but the app doesn't use that feature either.

The "playlist-modify-public" and "playlist-modify-private" permission does let the app creating your public and private playlists respectively, but doesn't use that feature. The "playlist-modify-public" and "playlist-modify-private" permission also allows for editing your public and private playlists respectively, but doesn't use that feature either.

### Q. Is there a way to log out of the app?
There is a feature to "log out" in the app, but all it really does is delete the access token that the app uses to do the stuff it needs to on your account.

If your concern is to remove access to your account from the app, the better option is to go to "Manage Apps" page on Spotify (https://www.spotify.com/account/apps/) and remove the app from there.
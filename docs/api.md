# Verify accounts and feed behavior

## Create two test users

Register through the client or send JSON to `POST /register` with `fName`, `lName`, `email`, `profileImageUrl`, `username` and `password`. Expect 201 for a new account and 409 for a duplicate email or username. Use distinct test identities.

Sign in through `POST /login` with email and password. Check the session using `GET /profile`. The [authentication controller](../contollers/authController.js) also handles `POST /logout`.

## Compare the feeds

Create a post with `POST /createpost` using `userId`, `caption` and `picturePath`. Replace each ID below with the relevant MongoDB user ID.

| Request | Selection |
| --- | --- |
| `GET /fetchposts?id=AUTHOR` | Excludes posts by the author supplied in the query |
| `GET /fetchposts?id=READER` | Includes the other account’s new post |
| `GET /fetchmyposts?id=AUTHOR` | Only posts created by this account |
| `GET /fetchlikedposts?id=READER` | Posts liked by the reader |
| `GET /fetchsavedposts?id=READER` | Posts saved by the reader |

If the new post appears on the profile but disappears from the author’s home feed, this follows the exclusion query in the [post controller](../contollers/postController.js). For edits, `POST /updatepost` expects a `post` object with an existing `_id`.

## Check social actions

Search through `GET /accounts` using `searchQuery` and `userId`. Send the acting account’s `userId` in the body of `POST /updatefriend/:friendId`, then read `GET /fetchfriends?id=…`. Notifications use a separate `POST /addnotification/:id` request with `notificationMessage`. See the [user controller](../contollers/userController.js) for profile and friendship updates.

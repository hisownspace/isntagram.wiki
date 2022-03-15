
## Login/Signup
***
- `GET /signup`
- `POST /signup`
- `GET /login`
- `POST /login`

## Pictures
***
- `POST /pictures` : upload a picture to the site
- `GET /pictures/<int:id>` : get the information about a specific picture
- `PUT /pictures/<int:id>` : alter the caption for a picture
- `DELETE /pictures/<int:id>` : remove a picture from the site
- `GET /pictures` : get a list of all pictures on the site

## Comments
***
- `POST /pictures/<int:id>/comments` : post a comment about a specific picture on the site
- `GET /pictures/<int:id>/comments` : get all of the comments for a specific picture on the site
- `PUT /comments/<int:id>` : edit a specific comment
- `DELETE /comments/<int:id>` : delete a specific comment

BONUS ROUTES:

## Following

- `POST /users/<int:id>/followers` : add current user as a follower of specified user
- `GET /users/<int:id>/followers` : get a list of all the followers of the specified user
- `GET /users/<int:id>/following` : get a list of all the users the current user is following


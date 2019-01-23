# HTML
* `GET / StaticPagesController#root`

# API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `notes`
* `GET /api/notes` - returns relevant notes
* `GET /api/notes/:id` - returns note
* `POST /api/notes` - creates a note
* `PATCH /api/notes/:id` - save a note being edited
* `DELETE /api/notes/:id` - delete a note

### `notebooks`
* `GET /api/notebooks` - returns relevant notebooks
* `GET /api/notebooks/:id` - returns a notebook
* `POST /api/notebooks` - creates a notebook
* `PATCH /api/notebooks/:id` - edit/update notebook
* `DELETE /api/notebooks/:id` - delete a notebook

### `tags`
* `GET /api/tags` - returns relevant tags
* `POST /api/tags` - creates a tag
* `PATCH /api/tags/:id` - edit / update tag
* `DELETE /api/tags/:id` - delete a tag
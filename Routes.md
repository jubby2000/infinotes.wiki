## Frontend Routes
* `/login`
* `/signup`
* `/notes`
* `/notes/:noteId`
* `/notebook/:notebookId/notes`
* `/notebook/:notebookId/notes/:noteId`
* `/tag/:tagId/notes`
* `/tag/:tagId/notes/:noteId`
***
## API Endpoints
### `users`
* `POST /api/users` - sign up

### `notes`
* `GET /api/notes` - returns all notes (filtered by `params`)
* `GET /api/notes/:id` - returns note
* `POST /api/notes` - creates a note
* `PATCH /api/notes/:id` - edit a note
* `DELETE /api/notes/:id` - remove a note

### `notebooks`
* `GET /api/notebooks` - returns all notebooks (filtered by `params`)
* `GET /api/notebooks/:id` - returns a notebook
* `POST /api/notebooks` - creates a notebook
* `PATCH /api/notebooks/:id` - edit a notebook
* `DELETE /api/notebooks/:id` - remove a notebook

### `tags`
* `GET /api/tags` - return all tags (filtered by `params`)
* `POST /api/tags/` - create a tag
* `DELETE /api/tags/:id` - remove a tag
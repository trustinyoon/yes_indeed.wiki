# Backend routes
## HTML
* `GET /` `StaticPagesController#root` 
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `jobs`
* `GET /api/jobs` - returns feed of jobs (filtered by `data/params`)
* `GET /api/jobs/:id` - returns specific job
* `POST /api/jobs` - creates job posting
* `PATCH /api/jobs/:id` - edit job posting
* `DELETE /api/jobs/:id` - remove a job posting

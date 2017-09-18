# API Endpoints

## users
GET /api/users - returns the user information for the User Search feature

POST /api/users - sign up

## task
GET /api/tasks - returns relevant tasks (filtered by data/params)

GET /api/tasks/:id - returns task

POST /api/task - creates a task

PATCH /api/tasks/:id - edit a task

DELETE /api/tasks/:id - remove a task

## project

GET /api/projects - returns relevant projects (filtered by data/params)

GET /api/projects/:id - returns project

POST /api/project - creates a project

PATCH /api/projects/:id - edit a project

DELETE /api/projects/:id - remove a project


## Frontend Routes

/login

/signup

/feed - user task feed, homepage

/project - creates a project

/users/:userId - user profile

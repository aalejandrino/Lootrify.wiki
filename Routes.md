## FrontEnd Routes
`/login`  
`/signup`  
`/dashboard`  
`/friends/:friendId`  
`/activity`  
`/demo`  

## API Endpoints  
### users  
* `GET /api/users` - returns the user information of created groups and for user search  
* `POST /api/users` - sign up and create a new account  

### session  
* `POST /api/session` - log in  
* `DELETE /api/session` - log out  

### groups  
* `GET /api/groups` - returns relevant groups  
* `GET /api/groups/:id` - returns a group searched by id  
* `POST /api/groups` - creates a group  
* `PATCH /api/groups/:id` - edits a group  
* `DELETE /api/groups/:id` - delete a group  


### bills  
* `GET /api/bills` - returns relevant bills  
* `GET /api/bills/:id` - returns a bill searched by id  
* `POST /api/bills` - creates a bill  
* `PATCH /api/bills/:id` - edits a bill  
* `DELETE /api/bills/:id` - delete a bill  

### comments (nested in bills)  
* `GET /api/bills/:bill_id/comments` - returns relevant comments of bill  
* `GET /api/bills/:bill_id/comments/:id` - returns a comment searched by id of bill  
* `POST /api/bills/:bill_id/comments` - creates a comment under a bill  
* `DELETE /api/bills/:bill_id/comments/:id` - deletes a comment under a bill  

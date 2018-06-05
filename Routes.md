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

### bills  
* `GET /api/bills` - returns relevant bills  
* `GET /api/bills/:id` - returns a bill searched by id  
* `POST /api/bills` - creates a bill  
* `PATCH /api/bills/:id` - edits a bill  
* `DELETE /api/bills/:id` - delete a bill  

### bill_memberships
* `GET /api/bill_membership` - returns relevant bill memberships
* `GET /api/bill_membership/:id` - returns a bill memberships searched by id  
* `POST /api/bill_membership` - creates a bill membership
* `PATCH /api/bill_membership/:id` - edits a bill membership
* `DELETE /api/bill_membership/:id` - delete a bill membership

### comments  
* `POST /api/bills/:bill_id/comments` - creates a comment under a bill  
* `DELETE /api/comments/:id` - deletes a comment under a bill  

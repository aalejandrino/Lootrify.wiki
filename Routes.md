
/login <br>
/signup <br>
/demo <br>
/sample snapshots on homepage <br>

## API Endpoints <br>
### users <br>
* GET <code>/api/users</code> - returns the user information of created groups and for user search <br>
* POST /api/users - sign up and create a new account <br>

### session <br>
* POST /api/session - log in <br>
* DELETE /api/session - log out <br>

### groups <br>
* GET /api/groups - returns relevant groups <br>
* GET /api/groups/:id - returns a group searched by id <br>
* POST /api/groups - creates a group <br>
* PATCH /api/groups/:id - edits a group <br>
* DELETE /api/groups/:id - delete a group <br>


### bills <br>
* GET /api/bills - returns relevant bills <br>
* GET /api/bills/:id - returns a bill searched by id <br>
* POST /api/bills - creates a bill <br>
* PATCH /api/bills/:id - edits a bill <br>
* DELETE /api/bills/:id - delete a bill <br>

### comments (nested in bills) <br>
* GET /api/bills/:bill_id/comments - returns relevant comments of bill <br>
* GET /api/bills/:bill_id/comments/:id - returns a comment searched by id of bill <br>
* POST /api/bills/:bill_id/comments - creates a comment under a bill <br>
* DELETE /api/bills/:bill_id/comments/:id - deletes a comment under a bill <br>

## FrontEnd Routes
<code>/login</code> <br>
<code>/signup</code> <br>
<code>/demo</code> <br>

## API Endpoints <br>
### users <br>
* <code>GET /api/users</code> - returns the user information of created groups and for user search <br>
* <code>POST /api/users</code> - sign up and create a new account <br>

### session <br>
* <code>POST /api/session</code> - log in <br>
* <code>DELETE /api/session</code> - log out <br>

### groups <br>
* <code>GET /api/groups</code> - returns relevant groups <br>
* <code>GET /api/groups/:id</code> - returns a group searched by id <br>
* <code>POST /api/groups</code> - creates a group <br>
* <code>PATCH /api/groups/:id</code> - edits a group <br>
* <code>DELETE /api/groups/:id</code> - delete a group <br>


### bills <br>
* <code>GET /api/bills</code> - returns relevant bills <br>
* <code>GET /api/bills/:id</code> - returns a bill searched by id <br>
* <code>POST /api/bills</code> - creates a bill <br>
* <code>PATCH /api/bills/:id</code> - edits a bill <br>
* <code>DELETE /api/bills/:id</code> - delete a bill <br>

### comments (nested in bills) <br>
* <code>GET /api/bills/:bill_id/comments</code> - returns relevant comments of bill <br>
* <code>GET /api/bills/:bill_id/comments/:id</code> - returns a comment searched by id of bill <br>
* <code>POST /api/bills/:bill_id/comments</code> - creates a comment under a bill <br>
* <code>DELETE /api/bills/:bill_id/comments/:id</code> - deletes a comment under a bill <br>

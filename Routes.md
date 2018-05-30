/login <br>
/signup <br>
/demo <br>
/sample snapshots on homepage <br>

## API Endpoints <br>
### users <br>
GET /api/users - returns the user information of created groups and for user search <br>
POST /api/users - sign up and create a new account <br>

### session <br>
POST /api/session - log in <br>
DELETE /api/session - log out <br>

### groups <br>
GET /api/groups - returns relevant groups <br>
GET /api/groups/:id - returns a group searched by id <br>
POST /api/groups - creates a group <br>
PATCH /api/groups/:id - edits a group <br>
DELETE /api/groups/:id - delete a group <br>

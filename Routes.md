# Routes

### **HTML**

* `GET /` `StaticPagesController#root`

## **API Endpoints**

### **User**

* `GET /api/#{user_name}` - user home page

### **session**

* `POST /api/session` - log in
* `DELETE /api/session` - log out


### **Events**

* `GET /api/events` - get all events
* `GET /api/events/:id` - get a single event

### **Notes**

* `GET /api/events/:eventId/note` - get notes for the event
* `POST /api/events/:eventId/note` - create a new note
* `PATCH /api/events/:eventId/note/noteId` - edit a note
* `DELETE /api/events/:eventId/note/noteId` - delete a note


## **Frontend Routes**

* `/` - home page
* `/login` - routes to the login page
* `/#{user_name}` - routes to user profile
* `/#{user_name}/events` - routes to events of user
* `/#{user_name}/events/:eventId/notes` - routes to notes of the user's particular event

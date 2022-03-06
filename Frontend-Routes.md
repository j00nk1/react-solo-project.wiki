## Landing Page
`/`
- All users can see and click on login or signup button from this page


## Signup Page
`/signup`
- An unregistered user can create an account 
- A registered user can click on 'login' link to go to login page
- When an account created, a main notebook will be created


## Login Page
`/login`
- A registered user can login
- An unregistered user can click on 'signup' link to go to signup page



---
**\*Only registered users can visit the following pages**

**\*A registered users can only see his/her notes/notebooks**


## User's Home Page
`/users/:userId`

- A user can see welcome message and a few of the recently created notes list in the main block

**Navbar(header) & sidebar**
- A user can see the navigation bar and sidebar to navigate from any pages
- The navbar has the logo with a link of the user's home page and a dropdown icon that has a logout button
- The sidebar has a + icon to create a note, search icon, note icon, and notebook icon


## Notebook List Page
`/users/:userId/notebooks/`

**Every user has a main notebook which is NOT removable**


- A user can read and click on the list of notebooks
- A user can see and click on the create notebook button/icon


## Notebook Creation Page(or modal)
`/users/:userId/notebooks/new`

- A user can create a note and save/cancel the creation
- After the creation, it will redirect to `/users/:userId/notebooks/:notebookId`


## Notebook's Note List Page
`/users/:userId/notebooks/:notebookId`


- A user can read the selected notebook's note list
- A user can see the delete notebook button on their custom notebooks
- If clicked on the delete button, alert will appear and confirm the deletion (all the notes in the notebook will be deleted as well)
- After the deletion, it will redirect to `/users/:userId/notebooks/`

## Note Creation Page
`/users/:userId/notebooks/:notebookId/notes/new`

- A user can create a note and save/cancel the creation
- After the creation, it will redirect to `/users/:userId/notebooks/:notebookId/notes/:noteId`


## User's Note's Page
`/users/:userId/notebooks/:notebookId/notes/:noteId`

- A user can click on a note from the list and read/edit/delete the note
- If clicked on the delete button, alert will appear and confirm the deletion
- After the deletion, it will redirect to `/users/:userId/notebooks/:notebookId/notes/`

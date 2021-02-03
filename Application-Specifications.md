## Wireframe
[[img/libra-wireframe.jpg]]

## Database schema
[[img/libra-schema.jpg]]

## Tier 1 (MVP):
<details>

- Database Schema (session, content)

### Editor Functionality
- Toolbar to format (bold, italics, hyperlink, bullet, etc...)

### Guest
- Guest can create note/document
- Guest can save/export to local machine in raw markdown format
- Guest can upload the markdown and continue where they left off
- Guest can add code snippets
- Guest can view the note/document rendered
- Guest can paste raw markdown / regular text, and will render normally
- Code Snippet Sandbox to run simple code

</details>

## Tier 2 (Stretch Goals):
<details>

- Each Guest will have a unique session key, that they can share with collaborators
- Collaborators can simultaneously edit
- Application can handle multiple sessions without collision
- Security on the server
- Deploy to Heroku and set up Travis Cl



</details>

## Tier 3:
<details>

- Code Snippet Sandbox to run complex code
- Code Snippet Sandbox to run different languages
- Chat/Draw feature

</details>

---

### Tech Stack

**Database**
- MySQL (Sequelize)

**Client & Server**
- React
- Redux
- Socket.io
- Express

**Parse**
- showdownjs vs markdown-it

**Sandbox**
- Docker (DockerODE)

**Deployment**
- Heroku
- Travis Cl

---

### Group Standards
**Git / GitHub**
- `git commit -m 'T1-FE (Spec Title): ....'`


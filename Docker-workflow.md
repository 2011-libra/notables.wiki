# Docker workflow

Each new document will get its own Docker container that lives on the main server. This container will have a unique ID that is specific to this document. The document will talk to it (via axios HTTP requests) as its own special "code-running server."

[Guide to handling this "security nightmare."](https://www.freecodecamp.org/news/running-untrusted-javascript-as-a-saas-is-hard-this-is-how-i-tamed-the-demons-973870f76e1c/) This summary uses AWS, not Heroku or other cloud service.

- When is the Docker container created?
- How long does it live? When does it get destroyed?

- There will be a "Run" button on each code snippet.
- When "Run" is called, that code will be sent via axios request to the Docker container.
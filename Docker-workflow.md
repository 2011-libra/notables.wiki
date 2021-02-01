# Docker workflow

Each new document will get its own Docker container that lives on the main server. This container will have a unique ID that is specific to this document. The document will talk to it (via axios HTTP requests) as its own special "code-running server."

[Guide to handling this "security nightmare."](https://www.freecodecamp.org/news/running-untrusted-javascript-as-a-saas-is-hard-this-is-how-i-tamed-the-demons-973870f76e1c/) This summary uses AWS, not Heroku or other cloud service.

- When is the Docker container created?
- How long does it live? When does it get destroyed?

- There will be a "Run" button on each code snippet.
- When "Run" is called, that code will be sent via axios request to the Docker container.

# Notes on above article

1. API rate-limits requests.
  - Many choices for frameworks and plugins. Used hapi-rate-limit.
  - Install, add to your API routes to protect.
2. Host has message queuing service (async jobs)
  - His version: The POST request is "dumped into an SQS message queue"
  - Heroku equivalent: [Background jobs](https://devcenter.heroku.com/articles/background-jobs-queueing)
3. In a VM, the launcher picks a message and spawns a Docker container
  - Launcher needs access to database, server, file system. All attackable! Should not touch the code. The code should not run in this context.
  - Launcher listens to SQS to pick up a new message.
  - Writes code to a dedicated work directory
  - Launches Docker container mounted on work directory (using Dockerode)
  - Monitor state of container
  - Reads output from the runner (in the docker container), sends message via AWS IOT to user
  - Clean up files and temporary work directory
4. The launcher spawns a docker container with a runner inside ...
  - File systems should not be accessible
  - Environment variables should not be accessible
  - Jobs (PID) from other uses should not be accessible
  - Container destroyed when finished running
  - Use --cap-add (https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities) to tweak what the container gets to do!
5. ... that is running VM2 ...
  - Restrict the Node standard library
  - VM2 whitelists the modules the code can access. (Block access to `process` for `process.exit()` or `process.env`; block `fs.read()` and maybe `fs.write()`)
6. ... which runs the code.
  - vm.run() stringified code.
  - How to record the output?
    - Write logging to stdout only.
    - Write images to "a shielded of temporary directory which gets erased after running."
  - Launcher then reads stdout of runner, parsing the string, "chopping out useful data based on prepended and appended control codes. This way the data is sanitized ..."
  - Images files read from disk, pushed to S3, accounting for file size and file corruption.
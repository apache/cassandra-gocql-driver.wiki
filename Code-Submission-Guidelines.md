As a project grows the challenge for maintaining the code base grows with it. To help us the maintainers of gocql we have created this page to outline some expectations when code is submitted for inclusion into the project.

### Add Name to AUTHORS
Upon first submission please update the AUTHORS file found at the root of the project with your name an email address.
### Comment Submitted Code
Please comment your code so that other users can understand what is going on and reduces the overall maintenance needed for the project. See [Effective Go](http://golang.org/doc/effective_go.html#commentary) for an explanation on comments.
### Create Test Cases
When resolving a bug if possible create one or more test cases that confirm the issue and can be used to validate its resolve. Also this will play a role in the automated testing to make sure that the issue doesn't resurface.
### Go Format Before Submission
Please run `go fmt` before submitting your code for review. This keeps the code clean and formatted in a consistent manner.

***

Again these are guidelines and are meant to keep people focused on developing the application and not worrying about spending large amounts of time cleaning up the project due to simple conventions that can neglected.
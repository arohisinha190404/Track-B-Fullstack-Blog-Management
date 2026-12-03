# Prompts.md — Sprint Track B

This file records AI assistance used for learning, debugging, and implementation planning. Review and understand every generated suggestion before using it.

## Prompts used
1. Explain how to connect an Express.js server to MongoDB Atlas securely using Mongoose and environment variables.
2. Explain how to design Mongoose User and Post schemas, including an ObjectId reference from Post to User.
3. Explain the difference between `Post.create()`, `Post.find()`, `Post.findByIdAndDelete()`, and `.populate()`.
4. Help design REST endpoints for creating, listing, and deleting posts, including input validation and useful HTTP status codes.
5. Explain how to sort posts by `createdAt` descending and limit the result to the three newest documents.
6. Review the API error handling and identify likely configuration or connection problems.
7. Explain how to test the API in Postman and verify that records persist in MongoDB Atlas.

## Understanding / verification checklist
- [ ] I can explain the MongoDB Atlas connection string and why it belongs in `.env`.
- [ ] I can explain the Post schema and the `authorId` reference.
- [ ] I can demonstrate POST `/users` and POST `/posts`.
- [ ] I can demonstrate GET `/posts` and show the populated author.
- [ ] I can demonstrate DELETE `/posts/:id`.
- [ ] I can demonstrate GET `/posts/recent` returning no more than three records.
- [ ] I have tested that data remains in Atlas after restarting the Express server.

## Important
Do not commit `.env`, database passwords, or Atlas credentials to GitHub. This file is a record of assistance, not a substitute for understanding or testing the implementation.

# 🚀 Team Task Manager (Full Stack Project)

**Create a task, edit it, drag it into place and remove it when you’re done.** This MERN app connects a React dashboard to an Express API and stores tasks in MongoDB.

[Open the demo](https://team-task-manager-amhb.onrender.com) · [Explore the dashboard](my-app/src/pages/Dashboard.js) · [Read the task API](backend/routes/task.js)

## Try the workflow

Use a disposable test account and sample tasks. The demo keeps accounts in server memory, so you may need to sign up again after a restart.

| Action | What to check |
| --- | --- |
| Add “Review dashboard” and “Check totals” | Both tasks appear in the list. |
| Rename “Check totals” to “Verify SQL totals” | Refresh and confirm the new title persists. |
| Drag the second task above the first | The order changes in the current view. Refreshing can reset it. |
| Delete the first task | Refresh and check that the deleted task stays gone. |

## How it works

- [React dashboard](my-app/src/pages/Dashboard.js) handles the list, editing and drag-and-drop interactions.
- The [login route](backend/routes/auth.js) issues a JSON Web Token. [Express middleware](backend/middleware/auth.js) checks the token on task requests.
- [Task routes](backend/routes/task.js) read and create tasks at `/api/tasks` and update or delete them at `/api/tasks/:id`. [Mongoose](backend/models/task.js) stores the title and user identifier.

## Run locally

You’ll need Node.js, npm and a running MongoDB instance. These commands use a local database.

```bash
git clone https://github.com/kvikitareddy-git/team-task-manager.git
cd team-task-manager/backend
npm install
npm install --no-save jsonwebtoken
```

Create a local `backend/.env` file with the following values. Keep it out of version control.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/team_task_manager
PORT=5000
```

Start the API with `npm start` from `backend/`. The extra installation step supplies the JWT library imported by the authentication code.

The [Axios client](my-app/src/services/api.js) points to the hosted API. To use your own database, set its `baseURL` to `http://localhost:5000/api` in your local copy. In a second terminal, start at the repository root.

```bash
cd my-app
npm install
npm start
```

Open [the local dashboard app](http://localhost:3000) and sign up with test details.

## Project scope

This is a learning project for testing task workflows. Before using real accounts, add persistent account storage, strengthen authentication and test access controls for each operation. The current task model saves titles and user identifiers. Priority and drag order are interface features only.

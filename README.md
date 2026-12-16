# My Task List

A to-do app built with React and TypeScript. Add tasks, rename them inline, mark them done, and filter the list.
The app logic is covered by React Testing Library tests.

## Features

- Add a task (blank names are ignored)
- Edit a task's name inline, with Save and Cancel
- Mark a task completed or undo it; completed tasks are struck through and can't be edited
- Remove a task
- Filter by **All**, **Active** or **Completed**, with a live count on each filter
- A counter of unfinished tasks

## Tech stack

- React 18 with TypeScript (Create React App)
- Bootstrap 5 for layout and styling
- Jest and React Testing Library

## Project structure

```
src/
├── App.tsx              # state: tasks, new-task input, active filter
├── TodoTypes.d.ts       # Task and TaskFilter types
├── App.test.tsx         # add, edit, remove, complete and un-complete flows
└── components/
    ├── TaskList.tsx     # renders the filtered list
    └── Task.tsx         # one task, with view and edit modes
```

## Getting started

Requires Node.js 16 or later.

```bash
git clone https://github.com/devbhagyashri/MyTaskListApp.git
cd MyTaskListApp
npm install
npm start        # http://localhost:3000
```

## Tests

```bash
npm test
```

The tests render the app and drive it the way a user would: they add a task, then edit it, remove it,
and toggle it completed and back, checking the filter counts after each step.

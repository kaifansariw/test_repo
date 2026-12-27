
# AtlasBoard

> A lightweight workspace for organizing projects, notes, and team activity.

![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Version](https://img.shields.io/badge/version-1.2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Overview

AtlasBoard is a sample project workspace that brings everyday planning tools into one place. It is designed for small teams, student groups, and independent makers who want a simple way to keep work visible.

## Features

- Create and organize workspaces.
- Add projects with descriptions and due dates.
- Break projects into manageable tasks.
- Assign tasks to team members.
- Filter tasks by status and priority.
- Keep a timeline of recent activity.
- Search projects and notes.
- Export a project summary.
- Use a responsive layout on desktop and mobile.

## Technology

| Layer | Technology |
|---|---|
| Interface | React |
| Language | TypeScript |
| Styling | Tailwind CSS |
| API | Node.js and Express |
| Storage | PostgreSQL |
| Testing | Vitest |

## Repository Layout

```text
atlasboard/
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── features/
│       ├── hooks/
│       ├── lib/
│       └── pages/
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   └── services/
├── docs/
├── tests/
├── .env.example
├── package.json
└── README.md
```

## Getting Started

### Requirements

- Node.js 20 or newer
- npm 10 or newer
- PostgreSQL 15 or newer

### Installation

```bash
git clone https://github.com/example/atlasboard.git
cd atlasboard
npm install
```

Copy the example environment file and update its values:

```bash
cp .env.example .env
```

Start the development environment:

```bash
npm run dev
```

The client is available at `http://localhost:5173`. The API runs at `http://localhost:4000`.

## Configuration

Example environment variables:

```env
NODE_ENV=development
PORT=4000
DATABASE_URL=postgresql://user:password@localhost:5432/atlasboard
SESSION_SECRET=replace_this_value
CLIENT_ORIGIN=http://localhost:5173
```

Do not commit real credentials. Use a secret manager for production deployments.

## Development Commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start local development |
| `npm run build` | Create production bundles |
| `npm run lint` | Check code quality |
| `npm run test` | Run automated tests |
| `npm run test:watch` | Run tests continuously |
| `npm run typecheck` | Validate TypeScript |

## Core Concepts

### Workspaces

A workspace is the top-level container for a group, its projects, and its members. Members can have different permissions depending on their role.

### Projects

Projects contain tasks, notes, milestones, and a small activity feed. A project should have a clear owner and an optional target date.

### Tasks

Tasks move through three basic states:

1. Backlog
2. In progress
3. Done

Tasks can also have priorities: low, normal, high, and urgent.

## API Sketch

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/workspaces` | List workspaces |
| `POST` | `/api/workspaces` | Create a workspace |
| `GET` | `/api/projects` | List projects |
| `POST` | `/api/projects` | Create a project |
| `GET` | `/api/tasks/:id` | Get one task |
| `PATCH` | `/api/tasks/:id` | Update a task |
| `DELETE` | `/api/tasks/:id` | Remove a task |

All protected routes require a valid authenticated session. Request validation is performed on the server.

## Testing Strategy

- Unit tests cover utility functions and business rules.
- Component tests cover important interface behavior.
- API tests verify status codes and response shapes.
- A small end-to-end suite checks the main user journey.

Before opening a pull request, run:

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

## Accessibility

The interface should support keyboard navigation, visible focus states, semantic headings, and labels for form controls. Color must not be the only way to communicate task status.

## Deployment

Build the application with `npm run build`, configure production environment variables, and deploy the client and API to your preferred hosting provider. Apply database migrations before directing traffic to a new release.

## Roadmap

- [x] Initial workspace layout
- [x] Project and task views
- [x] Basic filtering
- [ ] Email invitations
- [ ] Calendar integration
- [ ] Offline-friendly task drafts
- [ ] Audit log export
- [ ] Custom workspace themes

## Contributing

1. Fork the repository.
2. Create a branch from `main`.
3. Make a focused change.
4. Add or update tests.
5. Run the checks listed above.
6. Open a pull request with context and screenshots when useful.

Use descriptive commit messages such as `feat: add task filters` or `fix: handle empty project names`.

## Reporting Issues

Include the steps to reproduce the problem, expected behavior, actual behavior, and relevant logs. Remove passwords, tokens, and personal information before sharing diagnostic output.

## License

This sample project is provided under the MIT License. See the `LICENSE` file for the complete terms.

## Credits

Thanks to the maintainers of the tools and libraries used by this project, and to everyone who reports bugs or contributes improvements.

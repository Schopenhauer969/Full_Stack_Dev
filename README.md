<div align="center">

# Full Stack Development — Beginner to Advanced

**A practical, step-by-step course with explanations, examples, SQL, API design, and a complete React + Express + MySQL project.**

![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-2563eb)
![Frontend](https://img.shields.io/badge/Frontend-React-61dafb?logo=react&logoColor=111827)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?logo=nodedotjs&logoColor=white)
![Database](https://img.shields.io/badge/Database-MySQL-4479a1?logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## Table of Contents

- [1. What Is Full Stack Development?](#1-what-is-full-stack-development)
- [2. Technology Stack](#2-technology-stack)
- [3. Learning Roadmap](#3-learning-roadmap)
- [4. How a Full Stack Application Works](#4-how-a-full-stack-application-works)
- [5. Development Environment](#5-development-environment)
- [6. Beginner: HTML](#6-beginner-html)
- [7. Beginner: CSS](#7-beginner-css)
- [8. Beginner to Intermediate: JavaScript](#8-beginner-to-intermediate-javascript)
- [9. Git and GitHub](#9-git-and-github)
- [10. Frontend: React](#10-frontend-react)
- [11. Backend: Node.js and Express](#11-backend-nodejs-and-express)
- [12. Database: MySQL](#12-database-mysql)
- [13. REST API Design](#13-rest-api-design)
- [14. Complete Project: TaskFlow](#14-complete-project-taskflow)
- [15. Testing and Debugging](#15-testing-and-debugging)
- [16. Advanced Full Stack Topics](#16-advanced-full-stack-topics)
- [17. Security Checklist](#17-security-checklist)
- [18. Deployment](#18-deployment)
- [19. Common Errors and Solutions](#19-common-errors-and-solutions)
- [20. Practice Projects](#20-practice-projects)
- [21. Final Skills Checklist](#21-final-skills-checklist)
- [22. Official Documentation](#22-official-documentation)

---

## 1. What Is Full Stack Development?

**Full stack development** means building the client-facing part of an application, the server-side logic, and the database that stores information.

A full stack developer should understand how these parts communicate and how to build, test, secure, and deploy them.

| Layer | Main responsibility | Technologies in this course |
|---|---|---|
| Frontend | Displays pages and handles user interaction | HTML, CSS, JavaScript, React |
| Backend | Receives requests and applies business rules | Node.js, Express.js |
| API | Transfers data between frontend and backend | HTTP, REST, JSON |
| Database | Stores and retrieves application data | MySQL, SQL, MySQL2 |
| Developer tools | Source control and repeatable workflows | Git, GitHub, npm, VS Code |
| Delivery | Builds and runs the application for users | Environment variables, Docker basics, CI/CD |

### What you will build

You will build **TaskFlow**, a task management application. Users can:

- Create a task with a title, description, status, and due date.
- View all saved tasks.
- Edit an existing task.
- Mark a task as completed or reopen it.
- Delete a task.

This is a learning project. It demonstrates a complete CRUD flow, but it is not a complete multi-user production system. Authentication, authorization, automated tests, and production infrastructure are covered as next steps.

---

## 2. Technology Stack

The examples use JavaScript so that one language can be used in the browser and server.

| Technology | Purpose | Version baseline for this guide |
|---|---|---|
| Node.js | JavaScript runtime | Node.js 26 LTS |
| npm | Package manager | Included with Node.js |
| React | Frontend UI library | React 19.3 |
| Vite | Frontend development and build tool | Vite 8.4 |
| Express | Backend web framework | Express 5 |
| MySQL | Relational database | MySQL 8.4 LTS |
| MySQL2 | Node.js MySQL driver | mysql2 3.x |
| Zod | Request data validation | Zod 4 |

> **Version note:** Package releases change. Check the official release pages before starting a new project. Use stable releases, not `canary`, `beta`, `alpha`, or `experimental` packages for a normal learning project. The Node.js version used here satisfies the current Vite and Express requirements.

### Why use this stack?

1. JavaScript is used in both the browser and server.
2. React encourages reusable UI components.
3. Express provides routing and middleware for HTTP APIs.
4. MySQL is a widely used relational database.
5. MySQL2 supports promise-based database access and prepared statements.
6. Vite provides a fast development server and production build.

---

## 3. Learning Roadmap

Study the topics in order. Do not skip JavaScript fundamentals before starting React.

### Level 1 — Beginner

- [ ] Understand the web: browser, server, HTTP, and URL.
- [ ] HTML document structure, semantic elements, forms, and accessibility.
- [ ] CSS selectors, box model, Flexbox, Grid, and responsive design.
- [ ] JavaScript variables, data types, operators, conditions, loops, and functions.
- [ ] Arrays, objects, array methods, modules, and error handling.
- [ ] Basic Git commands and GitHub repositories.

### Level 2 — Frontend Developer

- [ ] React components, JSX, props, and events.
- [ ] State with `useState`.
- [ ] Effects with `useEffect`.
- [ ] Controlled forms and validation.
- [ ] Rendering lists with stable keys.
- [ ] Loading, error, empty, and success states.
- [ ] Calling APIs with `fetch` or a client library.
- [ ] React Router, reusable components, and state organization.

### Level 3 — Backend Developer

- [ ] Node.js, npm, modules, and environment variables.
- [ ] Express application setup.
- [ ] Routes, controllers, and middleware.
- [ ] REST conventions and HTTP status codes.
- [ ] Request validation and centralized error handling.
- [ ] Database connection pools and asynchronous queries.
- [ ] Authentication, authorization, and secure password storage.

### Level 4 — Database Developer

- [ ] SQL data types and table design.
- [ ] Primary keys, foreign keys, and constraints.
- [ ] `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.
- [ ] `JOIN`, grouping, aggregate functions, and subqueries.
- [ ] Indexes and query execution plans.
- [ ] Transactions and data integrity.
- [ ] Schema migrations, backups, and restore procedures.

### Level 5 — Advanced Full Stack Developer

- [ ] Pagination, filtering, sorting, and search.
- [ ] Role-based access control (RBAC).
- [ ] Automated unit, integration, and end-to-end tests.
- [ ] Logging, monitoring, and error tracking.
- [ ] Performance profiling and caching.
- [ ] Docker and deployment pipelines.
- [ ] CI/CD, secrets management, and production security.
- [ ] Maintainable architecture and technical documentation.

---

## 4. How a Full Stack Application Works

The browser does not normally connect directly to the database. It sends an HTTP request to the backend API. The backend validates the request, accesses the database, and sends a response.

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B -->|HTTP request with JSON| C[Express API]
    C --> D[Validation and Business Logic]
    D -->|SQL query| E[(MySQL Database)]
    E --> D
    D -->|JSON response| C
    C --> B
    B --> A
```

### Example request lifecycle

1. A user submits a task form in React.
2. React sends `POST /api/tasks` with a JSON body.
3. Express receives the request and parses the JSON.
4. Zod validates the fields.
5. The controller executes a parameterized SQL `INSERT` statement.
6. MySQL stores the new task.
7. Express returns HTTP `201 Created` and the saved task as JSON.
8. React updates the page.

### Important terms

| Term | Meaning |
|---|---|
| Client | The application making a request, usually the browser |
| Server | The application receiving and processing a request |
| HTTP | The protocol used for web requests and responses |
| API | A defined interface that lets software communicate |
| JSON | A text format for exchanging structured data |
| CRUD | Create, Read, Update, Delete |
| SQL | The language used to work with relational databases |
| Middleware | A function that runs during the request-response cycle |

---

## 5. Development Environment

Install these tools before coding:

1. **Node.js LTS** — https://nodejs.org/
2. **Visual Studio Code** — https://code.visualstudio.com/
3. **Git** — https://git-scm.com/
4. **MySQL Community Server** — https://dev.mysql.com/downloads/mysql/
5. **MySQL Workbench** (optional GUI) — https://dev.mysql.com/downloads/workbench/
6. A modern browser such as Chrome, Firefox, or Edge.

Verify installations in a terminal:

```bash
node --version
npm --version
git --version
```

Check that MySQL is running. The exact service-start command depends on your operating system and installation method.

### Terminal basics

```bash
pwd                 # Print the current directory
ls                  # List files (macOS/Linux)
cd folder-name      # Enter a directory
cd ..               # Move to the parent directory
mkdir my-project    # Create a directory
```

On Windows PowerShell, `Get-Location` and `Get-ChildItem` are alternatives to `pwd` and `ls`.

---

## 6. Beginner: HTML

**HTML (HyperText Markup Language)** defines the structure and meaning of a web page. It does not provide the page's full visual design or application logic.

### 6.1 Basic HTML document

Create `index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Website</title>
    <meta name="description" content="A beginner HTML example." />
  </head>
  <body>
    <header>
      <h1>Welcome to My Website</h1>
      <nav aria-label="Main navigation">
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section id="about">
        <h2>About Me</h2>
        <p>I am learning full stack development.</p>
        <img src="https://placehold.co/480x240" alt="A sample placeholder" />
      </section>

      <section id="contact">
        <h2>Contact</h2>
        <form action="/contact" method="post">
          <label for="email">Email address</label>
          <input id="email" name="email" type="email" required />

          <button type="submit">Send</button>
        </form>
      </section>
    </main>

    <footer>
      <p>&copy; 2026 My Website</p>
    </footer>
  </body>
</html>
```

**Explanation:**

- `<!doctype html>` tells the browser to use modern HTML parsing.
- `<html lang="en">` identifies the page language.
- `<head>` contains metadata and the page title.
- `<body>` contains visible page content.
- `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>` give content semantic meaning.
- `<label>` connects readable form text to its input.
- `required` asks the browser to check that the input is provided.

### 6.2 Common HTML elements

| Element | Purpose |
|---|---|
| `<h1>` to `<h6>` | Headings, ordered by importance |
| `<p>` | Paragraph |
| `<a>` | Link to another page or location |
| `<img>` | Image |
| `<ul>` / `<ol>` / `<li>` | Lists |
| `<form>` | Form submission area |
| `<input>` | User input |
| `<textarea>` | Multi-line text input |
| `<select>` / `<option>` | Selection list |
| `<button>` | Action button |
| `<table>` | Tabular data |

### 6.3 HTML practice

Create a profile page with a heading, profile image, short biography, skills list, and contact form. Use semantic elements and meaningful image alternative text.

---

## 7. Beginner: CSS

**CSS (Cascading Style Sheets)** controls colors, spacing, layout, typography, and responsive behavior.

### 7.1 Basic CSS

Create `style.css` and connect it to HTML with:

```html
<link rel="stylesheet" href="style.css" />
```

CSS example:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: #172033;
  background: #f4f6fb;
}

.container {
  width: min(100% - 32px, 960px);
  margin-inline: auto;
}

.card {
  padding: 24px;
  border: 1px solid #dce2ed;
  border-radius: 12px;
  background: #ffffff;
  box-shadow: 0 8px 24px rgb(20 30 50 / 8%);
}

.button {
  display: inline-block;
  padding: 10px 16px;
  border: 0;
  border-radius: 8px;
  background: #245fe8;
  color: white;
  cursor: pointer;
}

.button:hover {
  background: #174bc3;
}

@media (max-width: 600px) {
  .card {
    padding: 16px;
  }
}
```

### 7.2 CSS box model

Every normal CSS box has:

1. Content — the text, image, or child content.
2. Padding — space between content and border.
3. Border — the edge around the padding and content.
4. Margin — space outside the border.

Using `box-sizing: border-box` makes declared width and height include content, padding, and border.

### 7.3 Flexbox

Use Flexbox for one-dimensional layouts, such as a row or column.

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}
```

### 7.4 CSS Grid

Use Grid for two-dimensional rows and columns.

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

@media (max-width: 760px) {
  .dashboard {
    grid-template-columns: 1fr;
  }
}
```

### 7.5 CSS topics to master

- Selectors, specificity, inheritance, and the cascade.
- Units: `px`, `%`, `rem`, `em`, `vw`, and `vh`.
- Positioning: `static`, `relative`, `absolute`, `fixed`, and `sticky`.
- Flexbox and Grid.
- Pseudo-classes such as `:hover`, `:focus`, and `:disabled`.
- Responsive design and media queries.
- Transitions, transforms, and keyframe animations.
- Accessible focus indicators and sufficient color contrast.

---

## 8. Beginner to Intermediate: JavaScript

**JavaScript** adds behavior and application logic. Learn it well before learning React.

### 8.1 Variables and data types

```javascript
const appName = 'TaskFlow';
let taskCount = 3;
const isActive = true;
const selectedTask = null;

console.log(appName);
console.log(taskCount);
console.log(isActive);
console.log(selectedTask);
```

Use `const` by default. Use `let` when a variable must be reassigned. Avoid `var` in modern JavaScript unless maintaining older code.

### 8.2 Conditions

```javascript
const score = 82;

if (score >= 90) {
  console.log('Excellent');
} else if (score >= 60) {
  console.log('Passed');
} else {
  console.log('Try again');
}
```

### 8.3 Loops

```javascript
const names = ['Ada', 'Linus', 'Grace'];

for (const name of names) {
  console.log(name);
}
```

### 8.4 Functions

```javascript
function add(a, b) {
  return a + b;
}

const multiply = (a, b) => a * b;

console.log(add(10, 5));
console.log(multiply(10, 5));
```

A function receives input, performs work, and can return a value.

### 8.5 Arrays and array methods

```javascript
const tasks = [
  { id: 1, title: 'Learn HTML', completed: true },
  { id: 2, title: 'Learn CSS', completed: false },
  { id: 3, title: 'Learn JavaScript', completed: false }
];

const titles = tasks.map((task) => task.title);
const completedTasks = tasks.filter((task) => task.completed);
const taskTwo = tasks.find((task) => task.id === 2);

console.log(titles);
console.log(completedTasks);
console.log(taskTwo);
```

- `map()` transforms every item and returns a new array.
- `filter()` returns items that match a condition.
- `find()` returns the first matching item, or `undefined`.

### 8.6 Objects and destructuring

```javascript
const user = {
  id: 1,
  name: 'Alex',
  role: 'developer'
};

const { name, role } = user;
console.log(name, role);

const updatedUser = {
  ...user,
  role: 'senior developer'
};

console.log(updatedUser);
```

The spread syntax (`...`) copies enumerable properties into a new object. It is a shallow copy, not a deep clone.

### 8.7 Promises and async/await

Asynchronous code is used for tasks such as network requests and database operations.

```javascript
function wait(milliseconds) {
  return new Promise((resolve) => {
    setTimeout(resolve, milliseconds);
  });
}

async function runExample() {
  console.log('Starting...');
  await wait(1000);
  console.log('Finished after one second.');
}

runExample().catch((error) => {
  console.error('Unexpected error:', error);
});
```

`await` pauses the current async function until the promise settles. It does not block the entire JavaScript runtime.

### 8.8 Fetch an API

```javascript
async function loadUsers() {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users');

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error('Could not load users:', error.message);
  }
}

loadUsers();
```

`fetch()` does not reject just because a server returns `404` or `500`. Check `response.ok` or `response.status` yourself.

### 8.9 JavaScript topics to master

- Scope, closures, and hoisting.
- Primitive values and reference values.
- Equality: `===` versus `==`.
- Array and object methods.
- Template literals and destructuring.
- Modules: `export` and `import`.
- Promises, `async`, and `await`.
- `try`, `catch`, and `finally`.
- DOM events and form handling.
- JSON and HTTP requests.
- Event loop, microtasks, and asynchronous behavior.

---

## 9. Git and GitHub

**Git** tracks changes in your code. **GitHub** hosts Git repositories and supports collaboration.

### 9.1 Configure Git once

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use the email associated with your GitHub account if you want commits linked to that account.

### 9.2 Start a repository

```bash
mkdir my-fullstack-project
cd my-fullstack-project
git init
git add .
git commit -m "Initial commit"
```

### 9.3 Common commands

```bash
git status
git add .
git add README.md
git commit -m "Add task API"
git log --oneline
git branch
git switch -c feature/task-search
git switch main
git pull
git push
```

### 9.4 Connect a GitHub remote

Create an empty repository on GitHub, then use its actual URL:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git branch -M main
git push -u origin main
```

Replace both placeholders. Never commit passwords, API keys, database credentials, or `.env` files. Add them to `.gitignore`.

### 9.5 Good commit messages

```text
feat: add task creation endpoint
fix: validate task identifier
refactor: separate task routes from controllers
docs: improve installation guide
test: add task validation tests
```

---

## 10. Frontend: React

**React** is a JavaScript library for building user interfaces from components.

### 10.1 Create a React project with Vite

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

Choose the React JavaScript template when prompted. Vite prints the local address where the development site is running.

### 10.2 A React component

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}

export default function App() {
  return (
    <main>
      <Welcome />
    </main>
  );
}
```

A component is a reusable function that returns React elements (often written with JSX).

### 10.3 Props

Props pass data from a parent component to a child component.

```jsx
function UserCard({ name, role }) {
  return (
    <article className="user-card">
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}

export default function App() {
  return <UserCard name="Alex" role="Full Stack Developer" />;
}
```

### 10.4 State with useState

State stores information that can change while a component is displayed.

```jsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <p>Count: {count}</p>
      <button onClick={() => setCount((current) => current + 1)}>
        Increase
      </button>
    </section>
  );
}
```

Do not directly mutate React state. Use the setter and create a new array or object when changing structured state.

### 10.5 Render a list

```jsx
const products = [
  { id: 101, name: 'Keyboard' },
  { id: 102, name: 'Mouse' }
];

export default function ProductList() {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Use a stable, unique key such as a database ID. Avoid using an array index as a key when items can be inserted, removed, or reordered.

### 10.6 Controlled form

```jsx
import { useState } from 'react';

export default function TaskForm() {
  const [title, setTitle] = useState('');

  function handleSubmit(event) {
    event.preventDefault();
    console.log('Submitted title:', title);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="task-title">Task title</label>
      <input
        id="task-title"
        value={title}
        onChange={(event) => setTitle(event.target.value)}
        required
      />
      <button type="submit">Save</button>
    </form>
  );
}
```

A controlled input gets its value from React state and updates that state through `onChange`.

### 10.7 useEffect for loading data

```jsx
import { useEffect, useState } from 'react';

export default function UserList() {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState('');

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch('/api/users', {
          signal: controller.signal
        });

        if (!response.ok) {
          throw new Error(`Request failed: ${response.status}`);
        }

        setUsers(await response.json());
      } catch (requestError) {
        if (requestError.name !== 'AbortError') {
          setError(requestError.message);
        }
      }
    }

    loadUsers();
    return () => controller.abort();
  }, []);

  if (error) return <p role="alert">{error}</p>;
  return <pre>{JSON.stringify(users, null, 2)}</pre>;
}
```

The cleanup function aborts the request when the component unmounts. In a larger project, move network logic into a reusable API module or use a data-fetching library.

### 10.8 React topics to study next

- Component composition and children.
- Props versus state.
- State lifting and derived state.
- `useState`, `useEffect`, `useMemo`, and `useCallback`.
- Context API for shared state.
- React Router for navigation.
- Form validation and accessibility.
- Error boundaries.
- Code splitting and lazy loading.
- Server rendering and framework choices.

---

## 11. Backend: Node.js and Express

**Node.js** runs JavaScript outside the browser. **Express** helps create HTTP servers and APIs.

### 11.1 A basic Node.js program

Create `hello.js`:

```javascript
const message = 'Hello from Node.js';
console.log(message);
```

Run it:

```bash
node hello.js
```

### 11.2 Create an Express API

Create a backend directory and initialize it:

```bash
mkdir backend
cd backend
npm init -y
npm install express
```

For a simple ES module example, add `"type": "module"` to `package.json`, then create `server.js`:

```javascript
import express from 'express';

const app = express();
const PORT = 4000;

app.use(express.json());

app.get('/', (req, res) => {
  res.json({ message: 'API is running' });
});

app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello from Express' });
});

app.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

Run:

```bash
node server.js
```

Open `http://localhost:4000/api/hello` in a browser.

### 11.3 Routes and HTTP methods

```javascript
import { Router } from 'express';

const router = Router();

router.get('/', (req, res) => {
  res.json({ message: 'List records' });
});

router.post('/', (req, res) => {
  res.status(201).json({ message: 'Create a record', input: req.body });
});

router.patch('/:id', (req, res) => {
  res.json({ message: 'Update a record', id: req.params.id });
});

router.delete('/:id', (req, res) => {
  res.status(204).send();
});

export default router;
```

This is a route-learning example, not a database-backed implementation. The complete TaskFlow backend is included in the project folder.

### 11.4 Middleware

Middleware runs during the request-response cycle. It can inspect a request, add information, reject a request, or pass control to the next middleware.

```javascript
function requestLogger(req, res, next) {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
}

app.use(requestLogger);
```

If middleware neither sends a response nor calls `next()`, the request may remain unfinished.

### 11.5 Centralized error handling

Express error middleware has four parameters. Register it after routes and not-found middleware.

```javascript
app.use((error, req, res, next) => {
  if (res.headersSent) {
    return next(error);
  }

  console.error(error);
  res.status(500).json({ message: 'Internal server error' });
});
```

In Express 5, rejected promises returned by async route handlers are forwarded to error handling automatically. Do not expose stack traces, SQL messages, or secrets in production responses.

### 11.6 Backend project structure

```text
backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   └── taskController.js
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   ├── HttpError.js
│   │   └── notFound.js
│   ├── routes/
│   │   └── taskRoutes.js
│   ├── validators/
│   │   └── taskSchemas.js
│   ├── app.js
│   └── server.js
├── .env.example
└── package.json
```

**Why separate folders?** Routes define URLs, controllers implement request behavior, validators check incoming data, middleware handles shared request logic, and configuration files connect external services.

---

## 12. Database: MySQL

A relational database stores data in tables. Tables contain rows and columns, and relationships connect records.

### 12.1 Create a database and table

```sql
CREATE DATABASE company_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

USE company_db;

CREATE TABLE employees (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  full_name VARCHAR(120) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  salary DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
  department_id INT UNSIGNED NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Explanation:

- `INT UNSIGNED` stores a non-negative integer.
- `AUTO_INCREMENT` generates the next ID.
- `PRIMARY KEY` uniquely identifies each row.
- `VARCHAR(120)` stores a variable-length string up to 120 characters.
- `DECIMAL(10, 2)` is suitable for exact decimal quantities such as money.
- `NOT NULL` disallows `NULL` values.
- `UNIQUE` prevents duplicate values in the constrained column.

### 12.2 Insert data

```sql
INSERT INTO employees (full_name, email, salary)
VALUES
  ('Taylor Smith', 'taylor@example.com', 1500.00),
  ('Jordan Lee', 'jordan@example.com', 1800.00);
```

### 12.3 Read data

```sql
SELECT id, full_name, email, salary
FROM employees
ORDER BY full_name ASC;
```

Filter rows:

```sql
SELECT id, full_name, salary
FROM employees
WHERE salary >= 1600
ORDER BY salary DESC;
```

### 12.4 Update data

```sql
UPDATE employees
SET salary = 2000.00
WHERE id = 1;
```

Always check the `WHERE` clause before running an update. Without a `WHERE` clause, every row may be updated.

### 12.5 Delete data

```sql
DELETE FROM employees
WHERE id = 2;
```

Always check the `WHERE` clause before deleting data.

### 12.6 Relationships and foreign keys

```sql
CREATE TABLE departments (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE
);

ALTER TABLE employees
  ADD CONSTRAINT fk_employees_department
  FOREIGN KEY (department_id)
  REFERENCES departments(id)
  ON UPDATE CASCADE
  ON DELETE SET NULL;
```

A foreign key enforces a relationship. `ON DELETE SET NULL` clears the employee's department reference if the referenced department is deleted. Choose delete behavior based on the application's rules.

### 12.7 JOIN

```sql
SELECT
  employees.full_name,
  employees.email,
  departments.name AS department_name
FROM employees
LEFT JOIN departments
  ON employees.department_id = departments.id;
```

- `INNER JOIN` returns rows with matches on both sides.
- `LEFT JOIN` returns every row from the left table, including rows without a match.
- `RIGHT JOIN` returns every row from the right table, including rows without a match.

### 12.8 Aggregate functions

```sql
SELECT
  department_id,
  COUNT(*) AS employee_count,
  AVG(salary) AS average_salary,
  MAX(salary) AS highest_salary
FROM employees
GROUP BY department_id
HAVING COUNT(*) >= 2;
```

`WHERE` filters rows before grouping. `HAVING` filters grouped results.

### 12.9 Indexes

An index can improve reads for queries that filter, sort, or join on indexed columns. Indexes use storage and can make writes more expensive, so add them based on real query patterns.

```sql
CREATE INDEX idx_employees_department
ON employees(department_id);

EXPLAIN
SELECT id, full_name
FROM employees
WHERE department_id = 3;
```

Read the query plan and measure performance with representative data. Do not add an index to every column automatically.

### 12.10 Transactions

Transactions group database operations into one logical unit.

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 100.00
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100.00
WHERE id = 2;

COMMIT;
```

Use `ROLLBACK` instead of `COMMIT` when an operation fails. In application code, use one acquired connection for the whole transaction. A complete Node.js example appears in [Advanced Full Stack Topics](#162-transactions).

---

## 13. REST API Design

A REST-style API exposes resources through URLs and HTTP methods.

### 13.1 HTTP methods

| Method | Typical meaning | Example |
|---|---|---|
| GET | Read a resource | `GET /api/tasks` |
| POST | Create a resource | `POST /api/tasks` |
| PUT | Replace a resource | `PUT /api/tasks/12` |
| PATCH | Partially update a resource | `PATCH /api/tasks/12` |
| DELETE | Delete a resource | `DELETE /api/tasks/12` |

### 13.2 Common status codes

| Status | Meaning | Typical use |
|---|---|---|
| 200 | OK | Successful read or update |
| 201 | Created | Successful creation |
| 204 | No Content | Successful operation with no response body |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | User is not authenticated |
| 403 | Forbidden | Authenticated user lacks permission |
| 404 | Not Found | Resource or route does not exist |
| 409 | Conflict | Request conflicts with current data |
| 422 | Unprocessable Content | Semantically invalid input (when used by your API convention) |
| 429 | Too Many Requests | Rate limit reached |
| 500 | Internal Server Error | Unexpected server failure |

Choose a consistent error-response format and document it. A status code is part of the API contract.

### 13.3 JSON example

Request:

```http
POST /api/tasks HTTP/1.1
Content-Type: application/json

{
  "title": "Study REST APIs",
  "description": "Practise HTTP methods and status codes.",
  "status": "pending",
  "dueDate": "2026-12-31"
}
```

Response:

```json
{
  "data": {
    "id": 1,
    "title": "Study REST APIs",
    "description": "Practise HTTP methods and status codes.",
    "status": "pending",
    "dueDate": "2026-12-31"
  }
}
```

The exact TaskFlow response also contains `createdAt` and `updatedAt` fields.

---

## 14. Complete Project: TaskFlow

This section connects the frontend, backend, API, and MySQL database.

### 14.1 Project folder structure

```text
fullstack-course/
├── README.md
└── taskflow/
    ├── .gitignore
    ├── database/
    │   └── schema.sql
    ├── backend/
    │   ├── .env.example
    │   ├── package.json
    │   └── src/
    │       ├── config/database.js
    │       ├── controllers/taskController.js
    │       ├── middleware/errorHandler.js
    │       ├── middleware/HttpError.js
    │       ├── middleware/notFound.js
    │       ├── routes/taskRoutes.js
    │       ├── validators/taskSchemas.js
    │       ├── app.js
    │       └── server.js
    └── frontend/
        ├── .env.example
        ├── index.html
        ├── package.json
        ├── vite.config.js
        └── src/
            ├── api/tasks.js
            ├── App.jsx
            ├── index.css
            └── main.jsx
```

All source files are included in the accompanying `taskflow` starter-project archive. The sections below explain the important files and the commands needed to run them.

### 14.2 Database schema

File: `database/schema.sql`

```sql
CREATE DATABASE IF NOT EXISTS taskflow_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

USE taskflow_db;

CREATE TABLE IF NOT EXISTS tasks (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  title VARCHAR(120) NOT NULL,
  description TEXT NULL,
  status ENUM('pending', 'in_progress', 'completed') NOT NULL DEFAULT 'pending',
  due_date DATE NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  INDEX idx_tasks_status_created (status, created_at),
  CONSTRAINT chk_tasks_title_not_blank CHECK (CHAR_LENGTH(TRIM(title)) > 0)
) ENGINE=InnoDB;
```

The `tasks` table stores one task per row. The `status` column is restricted to the three values used by the frontend. The date is stored as a MySQL `DATE`, and timestamps record when a row was created and updated.

### 14.3 Backend environment variables

File: `backend/.env.example`

```env
NODE_ENV=development
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=change_me
DB_NAME=taskflow_db
DB_CONNECTION_LIMIT=10
```

Copy this file to `backend/.env` and replace `DB_PASSWORD` with your own local MySQL password. Do not put a real password in `.env.example` or commit `.env` to GitHub.

### 14.4 MySQL connection pool

File: `backend/src/config/database.js`

```javascript
import mysql from 'mysql2/promise';

export const pool = mysql.createPool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT || 3306),
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD || '',
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: Number(process.env.DB_CONNECTION_LIMIT || 10),
  queueLimit: 0,
  dateStrings: true
});
```

A connection pool reuses database connections. It is generally preferable to opening a brand-new connection for every request. The runnable project also checks required environment variables at startup.

### 14.5 Validate incoming data

File: `backend/src/validators/taskSchemas.js`

```javascript
import { z } from 'zod';

function isRealDate(value) {
  if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) return false;
  const [year, month, day] = value.split('-').map(Number);
  const date = new Date(Date.UTC(year, month - 1, day));
  return date.getUTCFullYear() === year &&
    date.getUTCMonth() === month - 1 &&
    date.getUTCDate() === day;
}

const dueDateSchema = z.string().refine(
  isRealDate,
  'Due date must be a real date in YYYY-MM-DD format.'
);

export const createTaskSchema = z.object({
  title: z.string().trim().min(1).max(120),
  description: z.string().trim().max(2000).nullable().optional(),
  status: z.enum(['pending', 'in_progress', 'completed']).optional(),
  dueDate: dueDateSchema.nullable().optional()
}).strict();

export const updateTaskSchema = createTaskSchema
  .partial()
  .refine((value) => Object.keys(value).length > 0, {
    message: 'Provide at least one field to update.'
  });
```

Validation must happen on the server. Browser validation improves user experience, but a client can send requests without using your React interface.

### 14.6 Express application

File: `backend/src/app.js`

```javascript
import cors from 'cors';
import express from 'express';
import helmet from 'helmet';
import taskRoutes from './routes/taskRoutes.js';
import { errorHandler } from './middleware/errorHandler.js';
import { notFound } from './middleware/notFound.js';

const app = express();

app.use(helmet());
app.use(cors({
  origin: process.env.CLIENT_ORIGIN || 'http://localhost:5173'
}));
app.use(express.json({ limit: '20kb' }));

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.use('/api/tasks', taskRoutes);
app.use(notFound);
app.use(errorHandler);

export default app;
```

`helmet()` sets security-related HTTP headers. CORS controls which browser origins may read responses from the API; it is not an authentication system. The JSON body limit helps avoid accepting unnecessarily large JSON request bodies.

### 14.7 Route file

File: `backend/src/routes/taskRoutes.js`

```javascript
import { Router } from 'express';
import {
  createTask,
  deleteTask,
  getTask,
  listTasks,
  updateTask
} from '../controllers/taskController.js';

const router = Router();

router.route('/')
  .get(listTasks)
  .post(createTask);

router.route('/:id')
  .get(getTask)
  .patch(updateTask)
  .delete(deleteTask);

export default router;
```

The route file maps HTTP methods and URLs to controller functions. It does not contain SQL statements.

### 14.8 Controller and prepared statements

The full controller is at `backend/src/controllers/taskController.js`. The important SQL pattern is:

```javascript
const [rows] = await pool.execute(
  'SELECT id, title, status FROM tasks WHERE id = ?',
  [taskId]
);
```

The `?` placeholder is a parameter. The database driver sends the value separately from the SQL structure. Use `execute()` with bound values for user-supplied data. Never concatenate untrusted text into SQL.

The controller in the starter project implements all five endpoints, validates IDs, maps update fields through a fixed allowlist, and returns `404` when the requested task does not exist.

### 14.9 Start the API server

File: `backend/src/server.js`

```javascript
import 'dotenv/config';
import app from './app.js';
import { pool } from './config/database.js';

const port = Number(process.env.PORT || 4000);

try {
  await pool.query('SELECT 1');
  console.log('Database connection established.');

  app.listen(port, () => {
    console.log(`TaskFlow API is running at http://localhost:${port}`);
  });
} catch (error) {
  console.error('Could not start the API. Check the database configuration.', error);
  await pool.end();
  process.exit(1);
}
```

The server starts listening only after the database connection check succeeds. This avoids telling you the API is ready when its required database is unavailable.

### 14.10 Frontend API service

File: `frontend/src/api/tasks.js`

```javascript
const API_BASE_URL = (
  import.meta.env.VITE_API_URL || 'http://localhost:4000/api'
).replace(/\/$/, '');

async function request(path, options = {}) {
  const { headers, ...restOptions } = options;
  const response = await fetch(`${API_BASE_URL}${path}`, {
    ...restOptions,
    headers: {
      'Content-Type': 'application/json',
      ...headers
    }
  });

  const body = await response.json().catch(() => ({}));

  if (!response.ok) {
    throw new Error(body.message || `Request failed: ${response.status}`);
  }

  return body;
}

export async function getTasks() {
  const body = await request('/tasks');
  return body.data;
}

export async function createTask(task) {
  const body = await request('/tasks', {
    method: 'POST',
    body: JSON.stringify(task)
  });
  return body.data;
}

export async function updateTask(id, task) {
  const body = await request(`/tasks/${id}`, {
    method: 'PATCH',
    body: JSON.stringify(task)
  });
  return body.data;
}

export async function deleteTask(id) {
  return request(`/tasks/${id}`, { method: 'DELETE' });
}
```

Centralizing fetch logic avoids repeating URL construction and error checks in every component. The starter project's implementation also displays a helpful message when the API cannot be reached.

### 14.11 React application

File: `frontend/src/App.jsx`

The complete React component is included in `taskflow/frontend/src/App.jsx`. Its main responsibilities are:

- Store the task list and form fields in React state.
- Load tasks when the page opens.
- Submit create and update requests.
- Refresh the list after a successful save.
- Delete a task after the user confirms.
- Toggle a task between `completed` and `pending`.
- Display loading, empty, and error states.

The component uses the API service rather than embedding URLs and fetch calls in each UI event handler. The corresponding responsive styles are in `frontend/src/index.css`.

### 14.12 Run the project

Open three terminals. Ensure MySQL is running before starting the API.

**Step 1 — Create the database**

From the `taskflow` directory, run the schema file:

```bash
mysql -u root -p < database/schema.sql
```

Enter your MySQL password when asked. You can also open `database/schema.sql` in MySQL Workbench and execute it.

**Step 2 — Configure the backend**

macOS/Linux:

```bash
cd backend
cp .env.example .env
```

Windows PowerShell:

```powershell
cd backend
Copy-Item .env.example .env
```

Edit `backend/.env` and set the correct MySQL password. Then install and start the backend:

```bash
npm install
npm run dev
```

Expected message:

```text
Database connection established.
TaskFlow API is running at http://localhost:4000
```

**Step 3 — Configure the frontend**

Open a second terminal at the `taskflow` directory.

macOS/Linux:

```bash
cd frontend
cp .env.example .env
```

Windows PowerShell:

```powershell
cd frontend
Copy-Item .env.example .env
```

Then run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite, normally `http://localhost:5173`.

**Step 4 — Test the health endpoint**

Open `http://localhost:4000/health`. A working API returns:

```json
{ "status": "ok" }
```

**Step 5 — Use the application**

Create a task in the form. It should appear in the task list. Edit it, change its status, and delete it to test the CRUD workflow.

### 14.13 API endpoint reference

Base URL: `http://localhost:4000/api`

| Method | Endpoint | Description | Success response |
|---|---|---|---|
| GET | `/tasks` | List all tasks | `200 OK` |
| GET | `/tasks/:id` | Get one task | `200 OK` |
| POST | `/tasks` | Create a task | `201 Created` |
| PATCH | `/tasks/:id` | Update provided fields | `200 OK` |
| DELETE | `/tasks/:id` | Delete a task | `200 OK` |

### 14.14 Test the API manually

List tasks:

```bash
curl http://localhost:4000/api/tasks
```

Create a task:

```bash
curl -X POST http://localhost:4000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Express","description":"Build my first API","status":"pending"}'
```

Update task `1`:

```bash
curl -X PATCH http://localhost:4000/api/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"completed"}'
```

Delete task `1`:

```bash
curl -X DELETE http://localhost:4000/api/tasks/1
```

Use an ID that exists in your database. On Windows PowerShell, `curl` may be an alias; use `curl.exe` or a tool such as Postman, Insomnia, or the REST Client extension.

---

## 15. Testing and Debugging

Testing checks whether software behaves as intended. Debugging finds and fixes the cause of unexpected behavior.

### 15.1 Types of tests

| Test type | What it checks | Example |
|---|---|---|
| Unit test | A small function in isolation | Validate a task title |
| Integration test | Multiple parts working together | API route connected to a test database |
| End-to-end test | A user workflow in the browser | Create a task from the UI |
| Regression test | A previously fixed issue stays fixed | Empty titles remain rejected |

### 15.2 A simple Node.js unit test

Create `math.js`:

```javascript
export function add(a, b) {
  return a + b;
}
```

Create `math.test.js`:

```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
import { add } from './math.js';

test('add returns the sum of two numbers', () => {
  assert.equal(add(2, 3), 5);
});
```

Run:

```bash
node --test
```

Node.js includes a built-in test runner. Larger projects may use Vitest, Jest, Supertest, Playwright, or other tools depending on their test strategy.

### 15.3 Debugging workflow

1. Read the complete error message.
2. Identify whether the problem is in the browser, API, or database.
3. Check the browser console and Network tab.
4. Check the backend terminal logs.
5. Test the API independently from React.
6. Run the SQL query directly in MySQL Workbench.
7. Fix the root cause, then add a test where practical.

---

## 16. Advanced Full Stack Topics

### 16.1 Pagination, filtering, and sorting

Do not return an unlimited number of database rows from a large production table. Use pagination.

Example SQL with bound values:

```javascript
const page = Math.max(1, Number(req.query.page) || 1);
const limit = Math.min(100, Math.max(1, Number(req.query.limit) || 20));
const offset = (page - 1) * limit;

const [rows] = await pool.execute(
  `SELECT id, title, status
   FROM tasks
   ORDER BY created_at DESC, id DESC
   LIMIT ? OFFSET ?`,
  [limit, offset]
);

const [[countRow]] = await pool.execute(
  'SELECT COUNT(*) AS total FROM tasks'
);

res.json({
  data: rows,
  meta: {
    page,
    limit,
    total: countRow.total,
    totalPages: Math.ceil(countRow.total / limit)
  }
});
```

For a real endpoint, validate query parameters as strictly as body data. If filtering by status or searching by title, build conditions from a fixed allowlist and bind every user-provided value. Never use user input as an SQL column name or sort direction.

### 16.2 Transactions

A transaction is important when several database changes must succeed or fail together, such as moving money between two accounts or creating an order with its order items.

```javascript
import { pool } from './config/database.js';

export async function transferMoney(fromId, toId, amount) {
  if (!Number.isFinite(amount) || amount <= 0) {
    throw new Error('Amount must be a positive number.');
  }

  const connection = await pool.getConnection();

  try {
    await connection.beginTransaction();

    const [debit] = await connection.execute(
      `UPDATE accounts
       SET balance = balance - ?
       WHERE id = ? AND balance >= ?`,
      [amount, fromId, amount]
    );

    if (debit.affectedRows !== 1) {
      throw new Error('Account not found or insufficient funds.');
    }

    const [credit] = await connection.execute(
      'UPDATE accounts SET balance = balance + ? WHERE id = ?',
      [amount, toId]
    );

    if (credit.affectedRows !== 1) {
      throw new Error('Destination account not found.');
    }

    await connection.commit();
  } catch (error) {
    await connection.rollback();
    throw error;
  } finally {
    connection.release();
  }
}
```

The example assumes an `accounts` table with a numeric `balance` column. In a financial application, also define currency precision, concurrency controls, audit records, authorization, idempotency, and domain-specific business rules. Never trust an amount supplied by a client without server-side checks.

### 16.3 Authentication and authorization

Authentication asks **who is the user?** Authorization asks **what is this user allowed to do?**

A secure authentication design should include:

- Password hashing with a password-hashing algorithm such as Argon2id. Never store plain-text passwords or use a fast general-purpose hash such as plain SHA-256 for passwords.
- Login throttling and sensible rate limits.
- Secure session management or a carefully designed token strategy.
- Server-side permission checks on every protected operation.
- Password reset and account recovery flows.
- HTTPS in production.
- Protection against CSRF when using cookie-based authentication, and XSS defenses for all browser applications.

Password-hashing example using Argon2:

```bash
npm install argon2
```

```javascript
import argon2 from 'argon2';

export async function hashPassword(plainPassword) {
  return argon2.hash(plainPassword, {
    type: argon2.argon2id
  });
}

export async function verifyPassword(passwordHash, plainPassword) {
  return argon2.verify(passwordHash, plainPassword);
}
```

This is only the password-hashing layer, not a complete login system. A complete authentication implementation must also handle sessions or tokens, cookies, CSRF, rate limits, account recovery, email verification where required, and authorization.

Example role check:

```javascript
export function requireRole(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({ message: 'Authentication required.' });
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ message: 'You do not have permission.' });
    }

    next();
  };
}
```

This middleware expects an earlier, correctly implemented authentication middleware to set `req.user`. It does not authenticate anyone by itself.

### 16.4 Rate limiting

Rate limiting restricts how frequently a client can call an endpoint. It can help reduce abuse and password-guessing attempts.

```bash
npm install express-rate-limit
```

```javascript
import { rateLimit } from 'express-rate-limit';

export const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: 'draft-8',
  legacyHeaders: false,
  message: { message: 'Too many attempts. Try again later.' }
});
```

Apply this middleware to login and other sensitive routes. For a multi-instance deployment, choose a rate-limit store shared across instances rather than relying on each process's memory.

### 16.5 Database query performance

Use `EXPLAIN` to inspect how MySQL plans a query:

```sql
EXPLAIN
SELECT id, title, status
FROM tasks
WHERE status = 'pending'
ORDER BY created_at DESC;
```

Performance principles:

- Fetch only the columns you need; avoid `SELECT *` in important endpoints.
- Add indexes based on filtering, join, and sorting patterns.
- Avoid N+1 query patterns.
- Paginate large result sets.
- Use a connection pool.
- Measure before and after each optimization.
- Keep database statistics and backups healthy.

### 16.6 Caching

Caching stores data temporarily so repeated requests can be served faster. Examples include browser caching, CDN caching, application memory caching, and Redis.

Before adding a cache, define:

- Which data is safe to cache.
- How long it may be stale.
- How updates invalidate or refresh cached values.
- Whether cached data must be separated by user or permission.

Do not cache private user data in a shared cache without an explicit isolation strategy.

### 16.7 Docker for a local MySQL database

Example `compose.yaml` at the project root:

```yaml
services:
  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: local_dev_password
      MYSQL_DATABASE: taskflow_db
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./database/schema.sql:/docker-entrypoint-initdb.d/01-schema.sql:ro
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-plocal_dev_password"]
      interval: 5s
      timeout: 5s
      retries: 20

volumes:
  mysql_data:
```

Start the database:

```bash
docker compose up -d
```

Stop the containers:

```bash
docker compose down
```

To remove the database volume and all stored local database data, use `docker compose down -v`. **Do not run that command unless you intentionally want to delete the development database.** Replace the example password and do not use it as a production secret.

### 16.8 CI workflow with GitHub Actions

A continuous integration workflow can install dependencies and run checks when code is pushed. Add `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  frontend-build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: taskflow/frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 26
          cache: npm
          cache-dependency-path: taskflow/frontend/package-lock.json
      - run: npm install
      - run: npm run build

  backend-check:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: taskflow/backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 26
          cache: npm
          cache-dependency-path: taskflow/backend/package-lock.json
      - run: npm install
      - run: npm run check
```

For a serious project, commit each `package-lock.json` and use `npm ci` in CI. Add automated tests and database integration tests before treating the workflow as a quality gate. Review third-party GitHub Actions and pin them to trusted versions or commit SHAs according to your organization's supply-chain policy.

### 16.9 TypeScript

TypeScript adds static types to JavaScript. Learn JavaScript first, then learn:

- Primitive and union types.
- Object types and interfaces.
- Function types.
- Generics.
- Type narrowing.
- `unknown` versus `any`.
- Typed React props and state.
- Typed Express request and response objects.

Example:

```typescript
type TaskStatus = 'pending' | 'in_progress' | 'completed';

interface Task {
  id: number;
  title: string;
  status: TaskStatus;
  dueDate: string | null;
}

function isCompleted(task: Task): boolean {
  return task.status === 'completed';
}
```

TypeScript does not replace runtime validation. Data received from an HTTP request is untrusted until validated.

---

## 17. Security Checklist

Security is part of the design, not a final decoration.

- [ ] Keep dependencies and runtime versions supported and patched.
- [ ] Store secrets in environment variables or a secrets manager.
- [ ] Never commit `.env` files, credentials, private keys, or production dumps.
- [ ] Validate and normalize all untrusted input on the server.
- [ ] Use parameterized SQL statements for data values.
- [ ] Allowlist dynamic SQL identifiers such as sort columns.
- [ ] Hash passwords with Argon2id, bcrypt, or another currently recommended password-hashing algorithm.
- [ ] Implement authentication and authorization on the backend.
- [ ] Use HTTPS in production.
- [ ] Configure CORS for known origins; do not use it as an access-control substitute.
- [ ] Use appropriate security headers.
- [ ] Rate-limit login and other sensitive endpoints.
- [ ] Avoid returning internal error details to clients.
- [ ] Use least-privilege database accounts.
- [ ] Protect cookie-based authentication against CSRF.
- [ ] Prevent XSS by escaping output and avoiding unsafe HTML injection.
- [ ] Back up the database and test restoration.
- [ ] Keep logs free of passwords, access tokens, and sensitive personal data.
- [ ] Review dependency vulnerabilities and remove unused packages.

The TaskFlow demo does not implement user login or per-user task ownership. Do not expose it as a private multi-user service without adding and testing those controls.

---

## 18. Deployment

Deployment makes the application available outside your development computer.

### 18.1 Production build

From the frontend folder:

```bash
npm install
npm run build
```

Vite produces static production files in `dist/`. A static hosting provider or web server can serve those files.

From the backend folder, install production dependencies and start the API with:

```bash
npm install --omit=dev
npm start
```

### 18.2 Production checklist

- Use a supported Node.js LTS release.
- Set `NODE_ENV=production`.
- Set secrets and database settings through the hosting platform's secure configuration.
- Configure `CLIENT_ORIGIN` to the real frontend origin.
- Set `VITE_API_URL` to the real API URL before building the frontend.
- Use a managed database or a properly secured database server.
- Use a dedicated database user with only the permissions the API needs.
- Enable TLS/HTTPS for public traffic and database connections where supported.
- Configure health checks and structured logs.
- Set up database backups and test restore procedures.
- Configure monitoring, error reporting, and alerts.
- Run migrations through a controlled deployment process.
- Confirm CORS, authentication, cookies, and CSRF behavior in the deployed environment.

### 18.3 Environment variables

Frontend variables prefixed with `VITE_` are exposed to the browser bundle. **Never put secrets in frontend environment variables.** Database passwords, signing keys, and private API credentials belong only on the server.

---

## 19. Common Errors and Solutions

| Error | Possible cause | What to check |
|---|---|---|
| `node is not recognized` | Node.js is missing or PATH is not updated | Install Node.js LTS and reopen the terminal |
| `npm is not recognized` | npm is not available in PATH | Reinstall Node.js or repair PATH |
| `EADDRINUSE` | The port is already occupied | Stop the other process or choose another port |
| `ECONNREFUSED` | API or database is not running | Start the service and check host/port |
| `ER_ACCESS_DENIED_ERROR` | Wrong MySQL username or password | Check `backend/.env` and MySQL privileges |
| `ER_BAD_DB_ERROR` | Database does not exist | Run `database/schema.sql` |
| `Table doesn't exist` | Schema was not imported into the expected database | Check `DB_NAME` and import the schema |
| Browser CORS error | Frontend origin differs from configured origin | Check `CLIENT_ORIGIN` and restart the API |
| `404 Not Found` | Wrong URL, route, or record ID | Check the HTTP method, endpoint, and database row |
| `400 Bad Request` | Request body failed validation | Check required fields and allowed values |
| React page is blank | JavaScript or module error | Check browser console and terminal output |
| API returns connection error | Frontend cannot reach the backend | Check `VITE_API_URL`, backend status, and network tab |

### Debug in the right order

1. Confirm MySQL is running and the database exists.
2. Confirm the backend starts without an error.
3. Open `http://localhost:4000/health`.
4. Call an API endpoint directly using `curl` or an API client.
5. Confirm the frontend `.env` URL matches the API address.
6. Check browser developer tools and backend logs.

---

## 20. Practice Projects

Build each project before moving to the next level. Add features gradually and keep each project's README updated.

| Level | Project | Features to practise |
|---|---|---|
| Beginner | Personal Portfolio | Semantic HTML, responsive CSS, accessible navigation |
| Beginner | Calculator | JavaScript functions, events, input validation |
| Beginner | To-do List | DOM, arrays, local storage |
| Intermediate | Blog Application | React components, routing, forms, REST API |
| Intermediate | Contact Manager | CRUD, MySQL relationships, validation |
| Intermediate | Inventory System | Products, categories, stock adjustments |
| Advanced | POS System | Orders, order items, transactions, roles, reports |
| Advanced | Learning Management System | Courses, lessons, enrollment, permissions |
| Advanced | E-commerce Platform | Cart, checkout, orders, payment-provider integration |
| Advanced | Admin Dashboard | RBAC, analytics, filtering, pagination, audit logs |

### Suggested POS database tables

A POS project can introduce these tables:

```sql
CREATE TABLE categories (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE products (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  category_id INT UNSIGNED NULL,
  name VARCHAR(150) NOT NULL,
  sku VARCHAR(80) NOT NULL UNIQUE,
  price DECIMAL(12, 2) NOT NULL,
  stock_quantity INT NOT NULL DEFAULT 0,
  FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL
);

CREATE TABLE orders (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_number VARCHAR(50) NOT NULL UNIQUE,
  subtotal DECIMAL(12, 2) NOT NULL,
  tax_amount DECIMAL(12, 2) NOT NULL DEFAULT 0,
  total_amount DECIMAL(12, 2) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_id BIGINT UNSIGNED NOT NULL,
  product_id INT UNSIGNED NOT NULL,
  quantity INT UNSIGNED NOT NULL,
  unit_price DECIMAL(12, 2) NOT NULL,
  line_total DECIMAL(12, 2) NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);
```

For a real POS, define how stock, refunds, discounts, taxes, payment status, voids, and audit history work. A sale should update the order, order items, and stock within a database transaction.

---

## 21. Final Skills Checklist

Use this list to measure your progress. You are not finished because you watched a tutorial; you are ready when you can build and explain the feature yourself.

### Frontend

- [ ] I can build a semantic HTML page.
- [ ] I can create responsive layouts with CSS Flexbox and Grid.
- [ ] I understand JavaScript functions, arrays, objects, and promises.
- [ ] I can build reusable React components.
- [ ] I can manage state and controlled forms.
- [ ] I can call an API and display loading, error, and success states.

### Backend

- [ ] I can create an Express server.
- [ ] I can design REST endpoints.
- [ ] I can separate routes, controllers, validation, and middleware.
- [ ] I can validate request parameters and bodies.
- [ ] I can return suitable HTTP status codes.
- [ ] I can handle errors without exposing secrets.

### Database

- [ ] I can design related MySQL tables.
- [ ] I understand primary keys and foreign keys.
- [ ] I can write CRUD queries and JOIN statements.
- [ ] I can use indexes and read `EXPLAIN` output.
- [ ] I can use parameterized queries and transactions.

### Professional workflow

- [ ] I can use Git branches, commits, pull, and push.
- [ ] I can write a clear project README.
- [ ] I can write and run automated tests.
- [ ] I can configure environment variables safely.
- [ ] I can build and deploy a frontend and backend.
- [ ] I can explain the complete request flow from browser to database.

---

## 22. Official Documentation

Use official documentation as the source of truth when APIs or versions change.

| Resource | Official link |
|---|---|
| HTML | https://developer.mozilla.org/en-US/docs/Web/HTML |
| CSS | https://developer.mozilla.org/en-US/docs/Web/CSS |
| JavaScript | https://developer.mozilla.org/en-US/docs/Web/JavaScript |
| React | https://react.dev/learn |
| Vite | https://vite.dev/guide/ |
| Node.js | https://nodejs.org/docs/latest/api/ |
| Node.js release schedule | https://github.com/nodejs/release |
| Express 5 | https://expressjs.com/en/ |
| MySQL 8.4 | https://dev.mysql.com/doc/refman/8.4/en/ |
| MySQL2 | https://sidorares.github.io/node-mysql2/ |
| Git | https://git-scm.com/doc |
| GitHub Docs | https://docs.github.com/ |
| OWASP Cheat Sheet Series | https://cheatsheetseries.owasp.org/ |

### Important security reading

- Password storage: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- SQL injection prevention: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- Authentication: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html

---

<div align="center">

## Keep Building. Keep Testing. Keep Learning.

**A full stack developer understands the complete path from a user action to validated business logic and reliable data storage.**

</div>

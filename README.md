# Project 2: Distributed Cloud IDE & Sandboxed Code Execution Platform

## Introduction

Distributed Cloud IDE is a web-based online code editor inspired by
VS Code and Replit. It allows users to write, execute, and view
code output directly from their browser without installing any
local development environment.

The platform uses Docker containers for isolated code execution
and WebSockets for real-time communication between the frontend
and backend.

## Problem Statement

Build an online coding platform where users can:

- Write code directly in the browser.
- Execute Python and JavaScript code.
- View real-time execution output.
- Run code inside isolated Docker containers.
- Save and manage their coding projects.

## Features

- **Online Code Editor** – VS Code-like editing experience.
- **Multi-Language Support** – Python and JavaScript.
- **Run Code** – Execute code with a single click.
- **Real-Time Terminal** – Instant output using WebSockets.
- **Docker Sandbox** – Isolated code execution environment.
- **Project Management** – Create, save, and manage projects.
- **Error Handling** – Display execution errors in the terminal.
- **Execution Timeout** – Limit long-running programs.
- **Responsive UI** – Desktop and mobile-friendly interface.

## Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript
- Tailwind CSS
- Socket.IO Client

### Backend
- Node.js
- Express.js
- REST API
- Socket.IO

### Database
- MongoDB Atls

### Containerization
- Docker
- Docker Images
- Docker Containers
- Docker SDK

### Real-Time Communication
- WebSockets
- Socket.IO

### Development Tools
- Git
- GitHub
- VS Code
- Postman
- Docker Desktop

## How It Works

1. User opens the online IDE.
2. User selects a programming language.
3. User writes code in the editor.
4. User clicks the Run button.
5. Backend receives the source code.
6. Backend creates an isolated Docker container.
7. Code executes inside the container.
8. Output is streamed to the browser using WebSockets.
9. Container is removed after execution.

## System Architecture

```text
       User (Browser)
             |
             v
    React.js Code Editor
             |
             v
    Node.js / Express.js
             |
      +------+------+
      |             |
      v             v
   MongoDB     Docker Engine
                    |
                    v
             Code Execution
                    |
                    v
             WebSocket Output
                    |
                    v
              Browser Terminal
```

## Project Structure

```text
Project-2-Repo/
│
├── client/
│   ├── src/
│   │   ├── services/
│   │   │  └── fileService.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── public/
│   └── package.json
│
├── server/
│   │ 
│   ├── config
│   │   └── db.js
│   ├── controllers/
│   │   └── executionController.js
│   ├── routes/
│   │   ├── executionRoutes.js
│   │   └── fileRoutes.js
│   ├── models/
│   │   └── File.js
│   ├── services/
│   │   └── dockerService.js
│   └── App.js
│
│
├── .gitignore
└── README.md
```

## Future Enhancements

- Support for C, C++, JavaScript, and python.
- Dark and light themes.
- File and folder management.
- Interactive terminal input.

## Project Goal

To build a scalable, real-time, browser-based coding platform
that enables users to write, execute, and manage code without
local environment setup.

## License

This project is developed for educational and learning purposes.
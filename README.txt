# Lab: Introduction to Full Stack Development

## Overview
This lab provides a foundational understanding of Full Stack Development and Web Architecture. It explores the relationship between the client-side and server-side components and the role of the MERN stack.

## Learning Objectives
- Explained the concept of Full Stack Development.
- Differentiated between Frontend and Backend responsibilities.
- Visualized Web Application Architecture.
- Understood the role of MongoDB in the MERN stack.

---

## 2. Client-Server Architecture (Conceptual)

In a typical web application, the flow of data works as follows:

1. **Client (Browser):** The user interface where users interact with the app.
2. **Frontend (UI Layer):** Built with React (for MERN), responsible for the look and feel. Located in the `/frontend` folder.
3. **Backend (Server):** Built with Node.js and Express, handles the logic and processes requests. Located in the `/backend` folder.
4. **Database (MongoDB):** The storage layer where data is kept and retrieved.

**Architecture Flow:**
`Client` <---> `Backend Server` <---> `Database (MongoDB)`

---

## 3. Project Folder Structure
The project is organized into two main layers:

```text
fullstack-intro/
│
├── frontend/     # Client-side code and UI components
├── backend/      # Server-side logic, APIs, and DB connection
└── README.md     # Project documentation and overview
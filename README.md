# Sample Blog Project

This project is a sample blog application built with React + TypeScript for the frontend and Flask for the backend. It includes PostgreSQL as the database and Cypress for end-to-end testing.

## Project Structure

```
/project-root
│
├── client
│   ├── cypress
│   │   ├── e2e
│   │   │   ├── api.cy.ts
│   │   │   └── blog.cy.ts
│   │   └── config.ts
│   ├── src
│   │   ├── App.css
│   │   ├── App.tsx
│   │   └── types.ts
│   └── package.json
│
└── server
    ├── app.py
    ├── db_setup.py
    ├── models.py
    └── requirements.txt
```
✨ SignetFlow Frontend
A modern React-based frontend for SignetFlow, the all-in-one e-signature platform.

Easily upload, preview, sign, and share PDFs digitally, with smooth UI and robust authentication.

Built with React, Tailwind CSS, react-pdf, Axios, Framer Motion.

🚀 Features

✅ User registration and login with JWT

✅ Upload PDF documents securely

✅ Preview PDFs with react-pdf

✅ Place signatures with drag-and-drop, custom fonts, (x,y) positions

✅ Font selection for personalized signatures

✅ Signature status: Pending, Signed, Rejected

✅ Audit trail viewing for signer, timestamp, IP

✅ Email signed documents directly

✅ Responsive and modern UI

✅ Works seamlessly with Render/Netlify/MongoDB Atlas


📂 Project Structure
signetflow-frontend/
├── public/
│   ├── index.html
│   └── favicon.ico
│
└── src/
    ├── App.jsx
    ├── main.jsx
    │
    ├── /components
    │   ├── Navbar.jsx
    │   ├── Footer.jsx
    │   └── (other shared components)
    │
    ├── /pages
    │   ├── Login.jsx
    │   ├── Register.jsx
    │   ├── Home.jsx
    │   ├── Upload.jsx
    │   ├── MyDocuments.jsx
    │   ├── Preview.jsx
    │   └── SignedDocuments.jsx
    │
    ├── /context
    │   └── AuthContext.js
    │
    └── /utils
        └── api.js


🌟 Pages & Routes

✅ /register – User signup

✅ /login – User login

✅ /home – Dashboard, upload new PDF

✅ /my-documents – View uploaded PDFs

✅ /preview/:id – Preview and sign PDF

✅ /signed-documents – List of signed PDFs with email share



💻 Technologies Used

✅ React

✅ Vite

✅ Tailwind CSS

✅ Axios

✅ React Router

✅ react-pdf

✅ Framer Motion

✅ Lucide Icons



🌐 Deployment

✅ Netlify recommended for frontend

✅ Render for backend

✅ MongoDB Atlas for database



❤️ Contributions

✅ Fork, Star, Submit PRs!

✅ Open issues to suggest features or report bugs.

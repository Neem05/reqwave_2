# 🌊 ResQWave – Real-Time Disaster Response Coordination System

## 📌 Overview

ResQWave is a full-stack web application designed to improve disaster response by connecting victims, volunteers, and administrators through a centralized platform. The system prioritizes emergency requests based on urgency, enables volunteer assignment, and provides real-time communication using Socket.io.

---

## ✨ Features

### 👤 Victim
- Submit emergency requests
- View request status
- Communicate with assigned volunteer
- Track request progress

### 🤝 Volunteer
- Secure login
- View assigned requests
- Accept or decline requests
- Real-time chat with victims
- Update task status

### 👨‍💼 Administrator
- Monitor all emergency requests
- View requests sorted by urgency
- Assign volunteers manually
- Verify medical volunteers
- Receive real-time notifications
- Resolve conflicts and close requests

---

## 🚀 Technologies Used

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- Prisma ORM
- SQLite

### Real-Time Communication
- Socket.io

### Authentication & Security
- bcrypt.js
- JWT (if implemented)
- Multer (File Upload)
- dotenv

### Development Tools
- Git
- GitHub
- Visual Studio Code
- Postman

---

## 📂 Project Structure

```
ResQWave/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── prisma/
│   ├── uploads/
│   ├── src/
│   └── package.json
│
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/<your-username>/ResQWave.git
```

### Backend

```bash
cd backend
npm install
```

Create a `.env` file.

Example:

```env
DATABASE_URL="file:./prisma/dev.db"
GROQ_API_KEY=your_groq_api_key
JWT_SECRET=your_secret_key
```

Run Prisma migration

```bash
npx prisma migrate dev
```

Generate Prisma Client

```bash
npx prisma generate
```

Start Backend

```bash
npm start
```

---

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## 🔄 Workflow

1. Victim submits an emergency request.
2. The system calculates an urgency score.
3. Admin reviews and prioritizes requests.
4. Admin assigns a suitable volunteer.
5. Volunteer accepts or declines the request.
6. Victim and volunteer communicate through real-time chat.
7. Admin monitors progress until the request is completed.

---

## 📊 Database Models

- User
- Request
- Assignment
- Proof
- ChatMessage

---

## 🔐 User Roles

- Victim
- Volunteer
- Medical Volunteer
- Administrator

---

## 🌟 Future Enhancements

- Persistent chat history
- GPS-based volunteer matching
- Mobile application
- Push notifications
- AI-based urgency prediction
- Analytics dashboard

---

## 👨‍💻 Team

- Judith Ann Benny
- Neema Vinod
- S. Reshma Sri
- Vani Sugovind S R

---

## 📜 License

This project was developed as part of an academic capstone project and is intended for educational purposes.

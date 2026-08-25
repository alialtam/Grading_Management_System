# Student Result Management System (Grading Management System)

## 1. Reasons for Choosing the Topic

There are many aspects as to why a Student Result Management System needs to be developed, and the basic factor is that students find it hard even to obtain and confirm results. The existing situation in terms of checking results is that a lot of them depend on paper-based documentation, traditional manual work, or the internet in different files and formats. Then came the idea of verification — requiring an identity card to be checked and signed for — which makes the process time-consuming and inconvenient, especially during busy periods such as when results are released after heavy examination sessions.

These factors prompted this project: a common and safe way of accessing results, uploaded by authorized personnel, without the risk of that confidential information being exposed. This is in line with today's trend of moving administrative tasks and information access online.

## 2. Goal of the Project

The main goal of this project is to build a secure, easy-to-use online portal for student result management. The system enables faculty to update student results with ease and gives students a secure area to view and confirm their scores. Specific objectives:

- **Single Point Access** — Students can access their results without navigating multiple systems.
- **Access Restriction** — Students can only access their own results, safeguarding academic information.
- **Remote Mark Verification** — Students can view marks online, saving time and travel for both students and faculty.
- **Quick Inserts** — Faculty can enter or correct results quickly, reducing the time to disseminate final results.

## 3. Customer Segment

- **Educational Institutions**: Schools, colleges, universities, and training centers needing a computerized system for distributing and verifying student results.
- **Support and Teaching Staff**: Faculty entering/monitoring marks, and administrative staff reconciling results.
- **Students**: The system's end users — login and check results through a secure, user-friendly web portal.
- **Parents and Guardians** (if applicable): Can log in and view their children's results securely.

## 4. Project Overview

The Student Result Management System is a full-stack web application targeting educational institutions and their stakeholders, built to manage results effectively and securely. It has a frontend for students/faculty and a backend handling authentication, data storage, and business logic.

**Key Features:**
- **Role-Based Access** — Faculty and students have different access levels, keeping data secure and private.
- **User-Friendly Interface** — Simple, accessible interface usable on any device.
- **Result Verification** — Students can view and confirm their marks without visiting the institution in person.
- **Audit Trail** — Changes and verifications are recorded for institutional tracking.

## 5. Technical Implementation

- **Frontend**: React.js (interactive, responsive UI) and a plain HTML/CSS/JS dashboard (`secondfront/`)
- **Backend**: Node.js + Express.js
- **Database**: MongoDB (via Mongoose)
- **Authentication**: JWT-based auth with role-based access control (student, faculty, admin)

### Project Structure

```
config/          # Database connection setup
controllers/     # Request handlers (auth, admin, course, faculty, student)
middleware/      # Auth middleware (JWT verification)
models/          # Mongoose schemas (User, Batch, Course, Division, Grade, Program)
routes/          # Express route definitions
secondfront/     # Static HTML/CSS/JS dashboard
index.js         # App entry point
```

## Getting Started

### Prerequisites
- Node.js and npm
- A MongoDB instance (local or Atlas)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/alialtam/Grading_Management_System.git
   cd Grading_Management_System
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables — copy the example file and fill in your own values (never commit your real `.env`):
   ```bash
   cp .env.example .env
   ```
   Edit `.env`:
   ```
   MONGO_URI=your_mongodb_connection_string_here
   JWT_SECRET=your_jwt_secret_here
   PORT=5000
   ```

4. Start the server:
   ```bash
   npm start
   ```

5. Open `secondfront/index.html` in your browser, or serve it, to access the dashboard.

## Contributors

Built as a joint project by **Ali Naif Al-Tam** and **[friend's name]**.

---
Department of Computer Science, Symbiosis Institute of Technology, Pune

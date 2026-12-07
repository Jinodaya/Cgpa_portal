# CGPA Portal

A web-based academic management application developed to simplify student GPA and CGPA calculations, manage semester credits, and monitor academic performance across different departments and batches.

## Overview

The CGPA Portal provides an organized platform for academic staff and Heads of Departments (HODs) to manage student academic records and calculate semester-wise and cumulative performance.

The application supports department-based access, batch management, student academic data handling, and academic report generation.

## Features

### Academic Management
- Calculate semester-wise Grade Point Average (GPA).
- Calculate cumulative Grade Point Average (CGPA).
- Manage semester-wise credits.
- Track student academic performance across multiple semesters.
- Handle arrear-clearing calculations.

### Staff Management
- Separate login access for Staff and HOD roles.
- Department-based account management.
- Create and manage staff accounts.
- Reset staff passwords.
- Change account passwords.

### Batch Management
- Manage student batches.
- Store and retrieve student academic records.
- Save semester credits and student performance data.
- Load and delete batch records.

### Reports and Data Handling
- Work with CSV-based academic data.
- Generate PDF reports.
- Print semester-wise and consolidated academic reports.
- View class summaries.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | Express Session, bcryptjs |
| Session Storage | connect-mongo |
| Data Processing | CSV, SheetJS (xlsx) |
| PDF Generation | jsPDF, jsPDF-AutoTable |
| Middleware | CORS, dotenv |

## Project Structure

```text
cgpa-web-main/
│
└── backend/
    │
    ├── cgpafinal/
    │   ├── index.html
    │   ├── mainlogin.html
    │   ├── hod.html
    │   ├── hod-cgpa.html
    │   ├── view-staff.html
    │   ├── change-password.html
    │   ├── reset-password.html
    │   ├── hod-change-password.html
    │   ├── IT2022-2026.csv
    │   ├── IT2024-2028.csv
    │   └── IT2025-2029.csv
    │
    ├── models/
    │   ├── User.js
    │   └── batch.js
    │
    ├── routes/
    │   ├── authroutes.js
    │   ├── batchroutes.js
    │   └── staffroutes.js
    │
    ├── server.js
    ├── seed.js
    ├── package.json
    └── package-lock.json
```

## Installation and Setup

### Prerequisites

- Node.js 22.x
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Jinodaya/Cgpa_portal.git
```

### 2. Navigate to the Backend Directory

```bash
cd Cgpa_portal/backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

Add your MongoDB connection string:

```env
MONGO_URI=your_mongodb_connection_string
PORT=3000
NODE_ENV=development
```

Configure a secure session secret through an environment variable before production deployment.

### 5. Start the Application

```bash
npm start
```

The application will run at:

```text
http://localhost:3000
```

## Application Access

Once the server is running, access the application through:

```text
http://localhost:3000/mainlogin.html
```

## Database

The application uses MongoDB to store:

- User account information
- Staff and HOD roles
- Department information
- Student batch records
- Semester credits
- Student academic performance data

Mongoose is used for database schema definition and database operations.

## Future Enhancements

- Advanced academic performance analytics.
- Interactive CGPA visualization.
- Enhanced student performance dashboards.
- Automated academic report generation.
- Improved authentication and access control.

## Author

**Jinodaya Devi G.**

GitHub: [Jinodaya](https://github.com/Jinodaya)

LinkedIn: [Jinodaya Devi](https://www.linkedin.com/in/jinodayadevi25/)

---

## License

No open-source license has currently been specified for this project.

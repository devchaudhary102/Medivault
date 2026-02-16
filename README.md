# 🏥 MediVault - Your Health Records, Anywhere 🌐

MediVault is a secure and user-friendly health record management system designed for patients, doctors, hospitals, and administrators. 
It provides an all-in-one solution to store, manage, and access medical records from anywhere.

## 🚀 Features

- ✅ **Role-based dashboards** for Admins, Doctors, Hospitals, and Patients
- ✅ **Secure login and signup** with role selection
- ✅ **Upload and manage** patient reports
- ✅ **View and download** health records (patient-specific)
- ✅ **Search patient records** by ID (doctor access)
- ✅ **Upload new reports** for patients (hospital access)
- ✅ **Admin dashboard** to manage doctors, hospitals, patients, and reports
- ✅ **Password recovery** (forgot password feature)
- ✅ **Prescription management** for doctors

## 🛠 Tech Stack

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: Express-session
- **File Uploads**: Multer
- **Password Hashing**: bcrypt
- **Email**: Nodemailer

## 📋 Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account
- npm or yarn

## 🚀 Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/MediVault.git
cd MediVault_main
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment variables**
```bash
cp .env.example .env
```
Then update `.env` with your MongoDB credentials and session secret:
```
MONGODB_URI=mongodb+srv://youruser:yourpassword@cluster0.xxxxx.mongodb.net/medivault
SESSION_SECRET=your-unique-secret-key-here
PORT=3000
```

4. **Start the server**
```bash
npm start
```
Or for development with auto-reload:
```bash
npm run dev
```

Server will be available at `http://localhost:3000`

## 📁 Project Structure

```
MediVault_main/
├── front/              # Frontend HTML/CSS files
├── routes/             # Express route handlers
├── schema/             # Mongoose schemas
├── uploads/            # Uploaded medical records
├── index.js            # Main server file
└── package.json        # Dependencies
```

## 🔐 Security Notes

- Database credentials are stored in `.env` (never committed)
- Remember to change `SESSION_SECRET` in production
- Ensure HTTPS is enabled in production
- Use strong passwords for MongoDB Atlas

## 📝 Default Roles

- **Admin**: Full access to all dashboards and management features
- **Doctor**: Can search patients and create prescriptions
- **Hospital Staff**: Can upload reports for patients
- **Patient**: Can view and download their own health records

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

## 📄 License

ISC

## 👨‍💻 Author

Your Name

## 🐛 Issues

If you find any issues, please report them on the GitHub issues page.

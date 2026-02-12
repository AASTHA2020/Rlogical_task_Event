# Event Booking Platform - MERN Stack

A modern event booking platform built with MERN stack (MongoDB, Express.js, React/Next.js, Node.js) featuring role-based authentication.

## Features

- 🔐 JWT-based authentication
- 👥 Role-based access (Admin/User)
- 🎨 Modern UI with Tailwind CSS
- 📱 Responsive design
- 🚀 Next.js 13 with App Router
- 📅 Event Management (Admin)
- 🖼️ Cloudinary Image Upload
- 📊 Event CRUD Operations
- ⚡ **Optimized Performance** - Smart loader system for slow API responses
- 🎯 **Enhanced UX** - Real-time progress indicators and timeout warnings
- 📈 **Performance Monitoring** - Request duration tracking and optimization

## Project Structure

```
├── backend/                 # Node.js/Express backend
│   ├── config/             # Database configuration
│   ├── middleware/         # Authentication middleware
│   ├── models/             # MongoDB models
│   ├── routes/             # API routes
│   └── server.js           # Server entry point
├── frontend/               # Next.js frontend
│   ├── app/                # Next.js 13 app directory
│   │   ├── components/     # React components
│   │   ├── admin-dashboard/ # Admin dashboard page
│   │   ├── user-dashboard/ # User dashboard page
│   │   └── page.tsx        # Welcome page
│   ├── lib/                # Utility functions
│   └── package.json        # Frontend dependencies
└── README.md
```

## 🧪 **Testing Credentials**

### **✅ Admin Panel Testing:**
- **Email**: `missaastha11@gmail.com`
- **Password**: `Aastha@123`
- **Role**: Admin
- **Access**: Admin Dashboard, User Management, Event Management

### **✅ User Panel Testing:**
- **Email**: `peterparker@gmail.com`
- **Password**: `peterparker`
- **Role**: User
- **Access**: User Dashboard, Event Booking, Profile Management

## 🚀 **Quick Start (Recommended)**

### **Run Both Backend & Frontend Together:**
```bash
# Install all dependencies
npm run setup

# Start both servers
npm run dev
```

### **Access URLs:**
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000


## Getting Started (Manual Setup)

### Prerequisites

- Node.js (v16 or higher)
- MongoDB (local or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
MONGODB_URI=mongodb://localhost:27017/event-booking
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
PORT=5000

# Cloudinary Configuration (Required for image uploads)
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
```

4. Start the backend server:
```bash
npm run dev
```

The backend will be running on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file in the frontend directory:
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

4. Start the frontend development server:
```bash
npm run dev
```

The frontend will be running on `http://localhost:3000`

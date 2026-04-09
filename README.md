# NutriScan Web App

NutriScan is a modern, multilingual web application designed to assist medical officers and healthcare workers in early detection, patient screening, and dietary management of varying nutritional deficiencies and related illnesses. It provides an intuitive interface for evaluating patient vitals and offers customized dietary protocols based on clinical assessments.

## Features

- **User Authentication:** 
  - Secure Signup and Login functionality.
  - Powered by a Node.js/Express backend using MongoDB and `bcrypt` for secure password hashing.
  
- **Multilingual Support:**
  - Full translations available in **English**, **Hindi (हिंदी)**, **Telugu (తెలుగు)**, and **Tamil (தமிழ்)** for accessibility in different regions.
  
- **Patient Screening & Diagnostics:**
  - Easy-to-use form to input patient vitals (Age, Height, Weight, Symptoms, etc.).
  - Built-in Diagnostic Engine categorizing health status into 20 specific profiles (such as Kwashiorkor, Marasmus, levels of Underweight/Obesity, Child Stunting, etc.).
  
- **Dietary Protocols:**
  - Auto-generated dietary recommendations and timelines based on the diagnostic category.
  - Protocols are available in multiple languages directly on the assessment summary.

- **Dashboard & Archives:**
  - Centralized dashboard summarizing Total Screened, Critical Cases, and At-Risk patients.
  - Live table for recent assessments and a complete patient database archive (currently leveraging browser `localStorage`).

## Tech Stack

### Frontend
- **HTML5** & **Vanilla CSS**: Responsive, clean, and interactive user interface.
- **Vanilla JavaScript**: Handles app logic, multi-language switching, diagnostic calculations, and frontend routing.

### Backend
- **Node.js** with **Express.js**: lightweight RESTful API for handling user authentication.
- **MongoDB** & **Mongoose**: Database schema to store registered users.
- **dotenv**: Environment variable management.

## Prerequisites

Before running the application locally, ensure you have the following installed:
- [Node.js](https://nodejs.org/en/) (v14 or higher recommended)
- A running [MongoDB](https://www.mongodb.com/) instance (local or MongoDB Atlas)

## Installation & Setup

1. **Clone the repository or navigate to the project directory:**
   ```bash
   cd nutriscanss
   ```

2. **Install all dependencies:**
   ```bash
   npm install
   ```

3. **Set up Environment Variables:**
   - Create a `.env` file in the root directory.
   - Add your MongoDB connection string and expected port:
     ```env
     PORT=3000
     MONGODB_URI=your_mongodb_connection_string_here
     ```

4. **Start the Application:**
   For development with auto-restart:
   ```bash
   npm run dev
   ```
   Or for standard startup:
   ```bash
   npm start
   ```

5. **Visit the App:**
   Open your browser and navigate to `http://localhost:3000`.

## Project Structure

```
nutriscanss/
├── models/
│   └── User.js         # Mongoose User Schema
├── node_modules/       # Node.js dependencies
├── .env                # Environment Variables (Create this)
├── .gitignore          # Git ignore rules
├── index.html          # Main HTML entry point (Frontend UI)
├── package.json        # Project metadata and scripts
├── package-lock.json   # Dependency lock file
├── script.js           # Frontend logic, diagnostics, language data
├── server.js           # Express App setup & Authentication endpoints
└── style.css           # Styling for the web app
```

## Usage Flow
1. **Signup/Login**: Create an account or log in as a Medical Officer.
2. **Dashboard Overview**: View aggregate statistics on screened patients.
3. **Patient Screening**: Navigate to the Patient Screening tab. Enter vitals and symptoms. Calculate health risks.
4. **Medical Records**: View historical data in the records archive.

## Team / Contributors
This project was developed collaboratively by a team. Here are the contributors who made NutriScan possible:

-
- **Perugu Manoj** - Frontend Development (UI/UX & Responsive Design)
- **Ponduri Sai Aditya** - Backend Development (Node.js, Express & Server Logic)
- **Sadhupati Pranitha** - Database & Authentication (MongoDB, Mongoose & Security)
- **Sampathi Purna Ganesh** - Core JavaScript Logic (Diagnostic Engine & Algorithms)
- **Sankuru Sujani Seelan** - Multilingual Support & Content Integration




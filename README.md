# 💰 PWA Budget Tracker

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-green)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-blue)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green)](https://www.mongodb.com/cloud/atlas)

## 📋 Description

A **Progressive Web Application (PWA)** budget tracker that allows users to track their withdrawals and deposits with or without an internet connection. The application works offline and syncs data automatically when the connection is restored, making it perfect for travelers or anyone with unreliable internet access.

## ✨ Features

- ✅ **Offline Functionality** - Add transactions even without an internet connection
- ✅ **Automatic Sync** - Offline transactions sync to the database when connection is restored
- ✅ **Installable PWA** - Install the app on your device for a native-like experience
- ✅ **Transaction History** - View all your deposits and withdrawals in a sortable table
- ✅ **Visual Analytics** - Interactive chart showing your balance over time
- ✅ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- ✅ **Real-time Updates** - Total balance updates instantly with each transaction

## 🚀 Live Demo

[View Deployed Application](https://your-heroku-app.herokuapp.com/)

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript (ES6+)
- Chart.js - Data visualization
- Font Awesome - Icons

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose ODM

### PWA Technologies
- Service Workers
- IndexedDB
- Web App Manifest
- Cache API

### Development & Deployment
- Heroku (Cloud hosting)
- MongoDB Atlas (Cloud database)
- Compression (Performance optimization)

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas account)
- npm or yarn package manager

### Local Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/pwa-budget-tracker.git
cd pwa-budget-tracker



2. ##    Install dependencies :


npm install

3. ##    Set up environment variables
    Create a .env file in the root directory:


PORT=3001
MONGODB_URI=mongodb://localhost/budget

For production with MongoDB Atlas:
env

MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/budget

 4. ##   Start the application :

# Production mode
npm start

# Development mode with auto-reload
npm run dev

5. ##    Open your browser :
    Navigate to http://localhost:3001

📱 Usage
Adding Transactions

  1.  Online Mode

        Enter transaction name (e.g., "Groceries", "Salary")

        Enter transaction amount

        Click "+ Add Funds" for deposits

        Click "- Subtract Funds" for expenses

        Transaction appears immediately in history and chart

 2.   Offline Mode

        Disable internet connection or check "Offline" in DevTools

        Add transactions as usual

        Transactions are saved locally using IndexedDB

        App continues to function normally

   3. Reconnecting Online

        When connection is restored, offline transactions automatically sync to the database

        No data loss guaranteed

Installing as PWA

Chrome/Edge:

    Click the install icon (+) in the address bar

    Or click "Install" in the browser menu

    The app will launch in its own window

Mobile (iOS/Android):

    Open in Safari/Chrome

    Tap "Share" button

    Select "Add to Home Screen"

🏗️ Project Structure
text

pwa-budget-tracker/
├── public/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── index.js
│   │   └── db.js
│   ├── icons/
│   │   ├── icon-192x192.png
│   │   └── icon-512x512.png
│   ├── index.html
│   ├── manifest.json
│   └── service-worker.js
├── models/
│   └── transaction.js
├── routes/
│   └── api.js
├── server.js
├── package.json
└── README.md

🔧 API Endpoints
Method	Endpoint	Description
GET	/api/transaction	Retrieve all transactions
POST	/api/transaction	Add a single transaction
POST	/api/transaction/bulk	Add multiple transactions (bulk sync)
📊 Database Schema
javascript

{
  name: String,      // Transaction name (required)
  value: Number,     // Transaction amount (positive or negative)
  date: Date         // Timestamp (default: Date.now)
}

🧪 Testing Offline Functionality

    Open Chrome DevTools (F12)

    Navigate to Application tab

    Select Service Workers

    Check the "Offline" checkbox

    Add transactions - they should save locally

    Uncheck "Offline" - transactions should sync

    Check IndexedDB → budget → pending to view queued transactions

🚢 Deployment to Heroku
Prerequisites

    Heroku CLI installed

    MongoDB Atlas account

Deployment Steps

    Create a Heroku app

bash

heroku create your-app-name

    Set up MongoDB Atlas

        Create a cluster on MongoDB Atlas

        Get your connection string

        Add your IP address to the whitelist

    Configure environment variables

bash

heroku config:set MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/budget

    Deploy to Heroku

bash

git push heroku main

    Open the application

bash

heroku open

📈 Performance Optimizations

    Compression: Gzip compression for faster load times

    Caching: Service worker caches static assets for offline access

    Lazy Loading: Chart.js loads only when needed

    IndexedDB: Efficient local storage for offline transactions

🤝 Contributing

Contributions are welcome! Please follow these steps:

    Fork the repository

    Create a feature branch (git checkout -b feature/AmazingFeature)

    Commit your changes (git commit -m 'Add some AmazingFeature')

    Push to the branch (git push origin feature/AmazingFeature)

    Open a Pull Request

📝 License

This project is licensed under the MIT License - see the LICENSE file for details.
👏 Acknowledgments

    Trilogy Education Services for the starter code and project requirements

    Chart.js for the visualization library

    MongoDB Atlas for cloud database services

    Heroku for deployment platform

📞 Contact

Your Name - Jeevan Thapa

Project Link: https://github.com/jthapa1987/pwa-budget-tracker.git
🙏 Support

If you found this project helpful, please give it a ⭐️ on GitHub!
📖 Additional Resources

    Progressive Web Apps Documentation

    Service Worker API

    IndexedDB API

    MongoDB Atlas Guide

    Heroku Node.js Deployment

🐛 Known Issues

    None currently. Please report issues on GitHub.

🗺️ Roadmap

    Add user authentication

    Add transaction categories

    Export data to CSV/PDF

    Add budget goals and notifications

    Dark mode support

    Multi-currency support

Built with ❤️ for the PWA Challenge




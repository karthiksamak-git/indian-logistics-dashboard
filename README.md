# 🇮🇳 Indian Logistics Intelligence Platform

**A High-Performance, Real-Time Logistics Dashboard built for the Indian Supply Chain Ecosystem.**

![Dashboard Preview](screenshots/dashboard.png)

## 🚀 Overview

This project is a modern, responsive web application designed to track, analyze, and forecast logistics operations across India. It simulates a **real-time production environment** by generating realistic shipment data between major Indian hubs (Mumbai, Delhi, Bengaluru, Chennai, etc.), complete with live currency conversion (INR), weather updates, and dynamic routing logic.

**No API Keys Required:** The system runs principally on a robust local data generator, ensuring 100% uptime and privacy while still fetching non-critical data (weather) from external sources.

## ✨ Key Features

### 1. 📦 Real-Time Shipment Tracking
- **Live Data Generator**: Simulates 50+ active shipments traversing real Indian pincodes.
- **Geospatial Logic**: Calculates actual distances (km) using Haversine formula between Indian cities.
- **Detailed Metrics**: Tracks Status (In Transit, Delivered), Commodity Type, Weight, and Value.

### 2. 💰 Indian Market Context
- **Currency Intelligence**: All financials are processed in **Indian Rupees (₹)** with real-time exchange rate logic.
- **Carrier Integration**: Tracking performance of major partners like *Blue Dart, DTDC, DHL India, and Delhivery*.
- **Commodity profiles**: Specific logic for Textiles, Pharmaceuticals, Electronics, and Auto Parts.

### 3. 📊 Advanced Analytics
- **Interactive Charts**: Visual breakdown of Revenue by State, Commodity Distribution, and Route Volume.
- **Performance Metrics**: Vendor rating systems and route efficiency scoring.
- **Export Capable**: Download shipment manifests as CSV instantly.

### 4. 🎨 Modern UX/UI
- **Dark Mode**: Fully supported, persistent dark/light theme switching.
- **Response Design**: Works on Desktop, Tablet, and Mobile.
- **Zero-Refresh SPA**: Single Page Application architecture for instant navigation.

## 📸 Gallery

### Analytics & Insights
Deep dive into state-wise performance and revenue trends.
![Analytics View](screenshots/analytics.png)

### Detailed Shipment Manifest
Complete sortable and searchable table of all active operations.
![Shipments View](screenshots/shipments.png)

### Theme Support
Seamless switching between Light and Dark modes for any operating environment.
![Light Mode](screenshots/darkmode.png)

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/karthiksamit/indian-logistics-dashboard.git
   ```

2. **Navigate to directory**
   ```bash
   cd indian-logistics-dashboard
   ```

3. **Run locally** (No build build step required!)
   Simply open `index.html` in your browser, or run a python server:
   ```bash
   python -m http.server
   ```
   Then visit `http://localhost:8000`

## 💻 Tech Stack

- **Core**: HTML5, Modern CSS3 (Variables, Flexbox/Grid), Vanilla JavaScript (ES6+)
- **Visualization**: Chart.js
- **Icons**: Phosphor Icons
- **Data**: Internal Logic Engine + Open-Meteo API (Weather) + ExchangeRate-API

---
*Built with ❤️ for the Indian Logistics Industry*

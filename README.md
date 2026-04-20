# 🛰️ Strategic Fusion Dashboard

A high-performance, multi-source intelligence fusion dashboard designed for situational awareness and real-time data visualization.

![License](https://img.shields.io/badge/license-ISC-blue.svg)
![Vite](https://img.shields.io/badge/tool-Vite-646CFF.svg)
![Leaflet](https://img.shields.io/badge/map-Leaflet-199900.svg)

## 🌐 Live Demo
**View it here:** [https://strategic-fusion-dashboard-ivory.vercel.app](https://strategic-fusion-dashboard-ivory.vercel.app)

## 🚀 Overview
The **Strategic Fusion Dashboard** integrates disparate intelligence streams—**OSINT**, **HUMINT**, **IMINT**, and **ESTIMATED Data**—into a unified geographical interface. Built with a dark-themed, operation-center aesthetic, it provides analysts with real-time statistics and a customizable activity log.

## ✨ Key Features
- **🗺️ Interactive Mapping**: Leaflet-based map with custom markers for different intelligence types and interactive popups.
- **📥 Data Ingestion**: Drag-and-drop support for CSV, JSON, and Satellite Imagery (JPG/PNG).
- **📊 Intelligence Summary**: Real-time counter for active intelligence nodes across all fused layers.
- **📜 Live Activity Log**: Chronological logging of all data ingestion events and system updates.
- **🌙 Professional UI**: Dark-mode optimized with glassmorphic elements and high-contrast visuals.

## 🛠️ Tech Stack
- **Frontend**: HTML5, Vanilla CSS, JavaScript (ES6+).
- **Maps**: Leaflet.js with CartoDB Dark Matter tiles.
- **Build Tool**: [Vite](https://vitejs.dev/) for high-performance development and bundling.
- **Deployment**: [Vercel](https://vercel.com/).

## 📦 Getting Started

### Prerequisites
- Node.js (v16+)
- npm

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/chennayaswanth/strategic-fusion-dashboard.git
   ```
2. Navigate to the directory:
   ```bash
   cd strategic-fusion-dashboard
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

### Development
Start the local development server:
```bash
npm run dev
```

### Build
Generate a production-ready build:
```bash
npm run build
```

## 📄 License
This project is licensed under the ISC License.

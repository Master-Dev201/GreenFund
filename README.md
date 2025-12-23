# GreenFund Frontend 🌱

A modern **React-based frontend application** for managing and monitoring **agricultural sustainability metrics**.  
GreenFund empowers farmers to track farms, monitor carbon emissions, receive AI-driven crop suggestions, and visualize environmental impact through an intuitive dashboard.

---

## Overview

GreenFund focuses on **sustainable agriculture** by combining data visualization, AI-assisted insights, and gamification.  
The frontend provides a responsive, interactive experience for farmers to make data-driven decisions that improve productivity while reducing environmental impact.

---

## Key Features

### 📊 Interactive Dashboard
- Real-time farm activity monitoring
- Weekly and daily CO₂ emissions visualization
- Trend analysis with interactive charts
- AI-powered crop recommendations
- Achievement badges for sustainable practices

### 🗺️ Farm Management
- Register and manage multiple farms
- Interactive map view with farm boundaries
- Soil health tracking and analysis
- Historical data visualization

### 🤖 AI & Smart Insights
- Crop suggestions based on soil data
- Sustainability improvement recommendations
- Environmental impact scoring

### 👥 Community & Support
- Farmer discussion forums
- Real-time chat support
- AI-powered chatbot assistance

### 📱 User Experience
- Fully responsive, mobile-first design
- Smooth animations with Framer Motion
- Interactive charts and notifications
- Cross-browser compatibility

---

## Screenshots

### Landing Page
<p align="center">
  <img src="./public/screenshots/gf-landing-page-screenshot.jpg" width="65%">
</p>

### Dashboard & Farms
| Farmer Dashboard | Farms (Card & Map View) |
|------------------|-------------------------|
| <img src="./public/screenshots/gf-dashboard-screenshot.jpg" width="90%"> | <img src="./public/screenshots/gf-farms-screenshot.jpg" width="90%"> |

### Farm Details & Soil Analysis
| Farm Details | Soil Analysis |
|-------------|---------------|
| <img src="./public/screenshots/gf-farmdetails-screenshot.jpg" width="90%"> | <img src="./public/screenshots/gf-soilanalysis-screenshot.jpg" width="90%"> |

---

## Tech Stack

- **Frontend:** React 18, Vite
- **Styling:** Tailwind CSS
- **Routing:** React Router DOM v6
- **State Management:** React Context API
- **Data Visualization:** Recharts
- **Maps:** React Leaflet
- **Animations:** Framer Motion
- **API Client:** Axios
- **Testing:** Jest, React Testing Library
- **Utilities:** date-fns

---

## Installation

### Prerequisites
- Node.js v18+
- npm v9+

### Setup
```bash
git clone https://github.com/Master-Dev201/GreenFund-test-Frontend.git
cd GreenFund-test-Frontend
npm install
npm run dev
````

The app will run at:
`http://localhost:5173`

---

## Project Structure

```plaintext
GreenFund-test-Frontend/
├── src/
│   ├── assets/          # Static assets
│   ├── components/      # Reusable UI components
│   ├── contexts/        # Global state (Auth, etc.)
│   ├── pages/           # Page-level components
│   ├── services/        # API integrations
│   ├── __tests__/       # Unit & integration tests
│   ├── App.jsx
│   └── main.jsx
├── public/
├── vite.config.js
├── tailwind.config.js
├── jest.config.js
└── package.json
```

---

## Environment Variables

Create a `.env` file:

```env
VITE_API_BASE_URL=your_api_base_url
```

---

## Testing

```bash
npm test
npm run test:watch
```

Includes:

* Component unit tests
* Page-level integration tests
* Mocked API services

---

## License

This project is licensed under the **MIT License**.

```
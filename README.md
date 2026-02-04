# MedGuide - Medical Information Platform

MedGuide is a modern, responsive web application built with React, Bootstrap, and CSS. It serves as a medical and healthcare information platform designed to help users understand medications, proper usage, and health guidance.

## Features

- **Home Page**: Hero section with tagline and quick-access search for medications
- **Medication Directory**: Searchable and categorized list of medicines with detailed information
- **Health Tips**: Educational articles about proper medication use and wellness tips
- **About Us**: Information about MedGuide's mission
- **Contact Page**: Contact form and support information
- **Registration & Login**: User authentication pages
- **Responsive Design**: Fully responsive layout for mobile, tablet, and desktop
- **Modern UI**: Clean, professional design with soft blue, white, light green, and gray color scheme

## Technology Stack

- **React 18.2.0**: Frontend framework
- **React Router DOM 6.20.0**: Client-side routing
- **Bootstrap 5.3.2**: CSS framework for responsive design
- **Vite**: Build tool and development server
- **Bootstrap Icons**: Icon library

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173` (or the port shown in the terminal)

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
medguide/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   └── Footer.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── MedicationDirectory.jsx
│   │   ├── HealthTips.jsx
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── Login.jsx
│   │   └── Register.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Pages

- **/** - Home page with hero section and features
- **/medications** - Medication directory with search and filter
- **/health-tips** - Health tips and safety guidelines
- **/about** - About MedGuide page
- **/contact** - Contact form and information
- **/login** - User login page
- **/register** - User registration page

## Design Features

- **Color Scheme**: Soft blue (#4A90E2), white, light green (#A8D5BA), and gray tones
- **Typography**: Inter font family for modern, readable text
- **Components**: Card-based layouts with soft shadows
- **Icons**: Bootstrap Icons for healthcare-related visuals
- **Responsive**: Mobile-first design approach

## Important Disclaimer

The information provided on MedGuide is for informational purposes only and should not be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult with a qualified healthcare provider before making any medical decisions.

## License

This project is created for educational purposes.

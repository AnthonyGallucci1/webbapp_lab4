# Portfolio Application

A modern, full-featured portfolio web application built with React and Vite.

## Features

- 🏠 **Home Page**: Welcome section with call-to-action
- 📁 **Projects**: Showcase your portfolio projects
- 🎓 **Education**: Display educational background
- 📧 **Contact**: Contact form for inquiries
- 🔐 **Authentication**: Login and registration system
- 👨‍💼 **Admin Dashboard**: Content management for administrators

## Tech Stack

- **Frontend**: React 19, React Router DOM
- **Build Tool**: Vite
- **Styling**: CSS with custom design system
- **Testing**: Vitest (Unit), Cypress (E2E)
- **State Management**: React Context API

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd portfolioapp
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run test` - Run unit tests
- `npm run test:e2e` - Run E2E tests
- `npm run lint` - Run ESLint

## Testing

### Unit Tests
```bash
npm run test
```

### E2E Tests
Make sure the dev server is running, then:
```bash
npm run test:e2e
```

## Deployment

### Build for Production
```bash
npm run build
```

The optimized files will be in the `dist` folder.

### Deploy to Vercel
```bash
vercel
```

### Deploy to Netlify
```bash
npm run build
netlify deploy --prod --dir=dist
```

## Demo Credentials

### User Account
- Email: any email (e.g., user@test.com)
- Password: any password

### Admin Account
- Email: admin@example.com
- Password: any password

## Project Structure

```
src/
├── components/      # Reusable components
├── context/         # React Context providers
├── pages/           # Page components
├── test/            # Test utilities
├── App.jsx          # Main app component
├── main.jsx         # Entry point
├── mockData.js      # Mock data for demo
└── index.css        # Global styles
```

## License

This project is created for educational purposes.

## Author

Your Name - Lab 4 Assignment

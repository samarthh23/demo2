# Lumen Portal

A modern, responsive user portal for managing internet subscriptions and plans.

## Features

- 🎨 Modern UI with gradient design and smooth animations
- 📊 Real-time data usage tracking with visual progress bars
- 📱 Fully responsive design for all devices
- 🔔 Notification system for important updates
- 💳 Subscription management and plan browsing
- 🎁 Special offers and discount codes

## Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (version 14 or higher)
- npm (comes with Node.js)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd lumen-portal
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open your browser and navigate to `http://localhost:3000`

## Available Scripts

- `npm start` - Runs the app in development mode
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (one-way operation)

## Technologies Used

- **React 18** - Frontend framework
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful icon library
- **Create React App** - Development environment

## Project Structure

```
src/
├── App.js              # Main app component
├── UserPortal.js       # Main portal component
├── index.js            # Entry point
└── index.css           # Global styles with Tailwind imports
```

## Features Overview

### Dashboard
- Welcome banner with gradient design
- Current plan overview
- Data usage tracking with progress visualization
- Quick action buttons

### Plan Management
- Browse available internet plans
- Compare features and pricing
- Upgrade/downgrade subscriptions
- AI-powered recommendations

### Subscription Details
- View current subscription status
- Track usage statistics
- Manage renewal dates
- Cancel or reactivate services

### Notifications
- Real-time updates
- System alerts
- Recommendation notifications
- Reminder messages

## Customization

The app uses Tailwind CSS for styling. You can customize the design by:
1. Modifying the Tailwind classes in components
2. Updating the color scheme in `tailwind.config.js`
3. Adding custom CSS in `src/index.css`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

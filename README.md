# 🎬 Netflix Clone - Users

A React-based Netflix clone application featuring user authentication, responsive UI, and dynamic content display. This project demonstrates modern React development practices with routing, component structure, and user management.

## 📋 Table of Contents

- [Features](#features)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Installation](#installation)
- [Usage](#usage)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **User Authentication**: Login and registration system for users
- **Home Page**: Main landing page with content browsing
- **Login Page**: Secure user authentication interface
- **Responsive Design**: Mobile-friendly and beautiful UI
- **Icon Support**: Rich icon library with React Icons
- **Client-side Routing**: Seamless navigation using React Router DOM
- **Custom Styling**: Enhanced CSS with custom styling options

## 📁 Project Structure

```
netflix-clone-users/
├── public/
│   ├── index.html          # Main HTML file
│   ├── manifest.json       # PWA manifest
│   └── robots.txt          # SEO robots file
├── src/
│   ├── assets/
│   │   ├── background/     # Background images
│   │   ├── css/
│   │   │   └── custom.css  # Custom styles
│   │   └── image/          # Image assets
│   ├── pages/
│   │   ├── HomePage.jsx    # Home page component
│   │   ├── LoginPage.jsx   # Login page component
│   │   └── index.js        # Pages export
│   ├── App.js              # Main App component
│   ├── App.test.js         # App tests
│   ├── index.js            # React entry point
│   ├── index.css           # Global styles
│   ├── reportWebVitals.js  # Performance monitoring
│   └── setupTests.js       # Test configuration
├── package.json            # Project dependencies and scripts
└── README.md              # Project documentation
```

## 🛠️ Tech Stack

- **React 18.0.0** - Modern JavaScript library for building user interfaces
- **React Router DOM 6.3.0** - Client-side routing and navigation
- **React Icons 4.3.1** - Popular icon library
- **React DOM 18.0.0** - React DOM rendering
- **React Scripts 5.0.1** - Build scripts and configuration
- **Testing Libraries** - Jest DOM, React Testing Library, User Event

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher) or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Netflix_clone-users-master
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

The application will open automatically at [http://localhost:3000](http://localhost:3000)

## 📜 Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in development mode.
- Opens [http://localhost:3000](http://localhost:3000) automatically
- The page reloads when you make changes
- Lint errors are displayed in the console

### `npm test`

Launches the test runner in interactive watch mode.
- Useful for running unit tests and integration tests
- Changes are re-evaluated automatically

### `npm run build`

Builds the app for production to the `build` folder.
- Bundles React in production mode
- Optimizes the build for the best performance
- Minifies files and includes content hashes
- Ready for deployment

### `npm run eject`

**Note:** This is a one-way operation. Once you eject, you can't go back!

Ejects configuration files to have full control over webpack, Babel, ESLint, and other dependencies.

## 🎯 Usage

### Navigation

The app uses React Router for navigation between pages:
- **Home Page** - Main landing page with content display
- **Login Page** - User authentication interface

### Pages

#### HomePage.jsx
Main page displaying Netflix content and user interface.

#### LoginPage.jsx
User authentication page with login/registration forms.

## 🌐 Deployment

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build/` folder.

### Deployment Options

The app can be deployed to various platforms:
- **Vercel** - Recommended for React apps
- **Netlify** - Easy deployment with CI/CD
- **GitHub Pages** - Free static hosting
- **AWS S3 + CloudFront** - Scalable deployment
- **Traditional Web Servers** - Apache, Nginx, etc.

### Example: Deploy to Vercel

```bash
npm install -g vercel
vercel
```

## 🧪 Testing

Run tests with:
```bash
npm test
```

Tests use:
- **Jest** - Test runner
- **React Testing Library** - React component testing
- **User Event** - User interaction simulation

## 📦 Dependencies

See `package.json` for a complete list. Key dependencies:

| Package | Version | Purpose |
|---------|---------|---------|
| React | ^18.0.0 | UI library |
| React DOM | ^18.0.0 | DOM rendering |
| React Router DOM | ^6.3.0 | Routing |
| React Icons | ^4.3.1 | Icon components |
| React Scripts | 5.0.1 | Build tooling |
| Web Vitals | ^2.1.4 | Performance metrics |

## 📱 Browser Support

The app supports:
- Latest Chrome
- Latest Firefox
- Latest Safari
- Modern browsers with ES6 support

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 🔗 Useful Resources

- [React Documentation](https://reactjs.org/)
- [React Router Documentation](https://reactrouter.com/)
- [Create React App Documentation](https://facebook.github.io/create-react-app/)
- [React Icons Documentation](https://react-icons.github.io/react-icons/)

## 📧 Support

For support, please open an issue in the repository or contact the project maintainers.

---

**Happy Coding!** 🚀

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

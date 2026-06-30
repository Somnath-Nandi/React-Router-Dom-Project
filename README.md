# React Router Project

A modern React application demonstrating advanced routing capabilities using React Router v7. This project showcases nested routes, dynamic routing, route loaders, and a responsive layout with Tailwind CSS styling.

## Overview

This is a fully-featured single-page application (SPA) that demonstrates key concepts in modern React development, including React Router DOM implementation, component-based architecture, and responsive UI design.

## Features

- **React Router v7**: Advanced routing with nested routes and dynamic parameters
- **Layout System**: Master layout with persistent header and footer
- **Dynamic Routes**: User profiles with URL parameters (e.g., `/user/:userid`)
- **Route Loaders**: Asynchronous data fetching using route loaders
- **Responsive Design**: Tailwind CSS for mobile-friendly interface
- **Navigation**: Active link highlighting and smooth navigation between pages
- **API Integration**: Real-time GitHub user data fetching

## Project Structure

```
src/
├── components/
│   ├── About/
│   │   └── About.jsx
│   ├── Contact/
│   │   └── Contact.jsx
│   ├── Footer/
│   │   └── Footer.jsx
│   ├── Github/
│   │   └── Github.jsx          # Fetches GitHub user data
│   ├── Header/
│   │   └── Header.jsx          # Navigation header
│   ├── Home/
│   │   └── Home.jsx            # Landing page
│   └── User/
│       └── User.jsx            # Dynamic user profile
├── App.jsx                      # Root component
├── Layout.jsx                   # Master layout with Outlet
├── main.jsx                     # Application entry point & router configuration
└── index.css                    # Global styles
```

## Routes

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | Home | Landing page with call-to-action |
| `/about` | About | About page |
| `/contact` | Contact | Contact page |
| `/user/:userid` | User | Dynamic user profile page |
| `/github` | Github | GitHub user information (Somnath-Nandi) |

## Technology Stack

### Core Dependencies
- **React** (v19.2.5) - UI library
- **React DOM** (v19.2.5) - DOM rendering
- **React Router DOM** (v7.18.1) - Client-side routing

### Styling
- **Tailwind CSS** (v4.3.2) - Utility-first CSS framework
- **@tailwindcss/vite** (v4.3.2) - Vite integration for Tailwind

### Development Tools
- **Vite** (v8.0.9) - Fast build tool and dev server
- **ESLint** (v9.39.4) - Code quality linting
- **@vitejs/plugin-react** (v6.0.1) - Vite React plugin

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

```bash
# Install dependencies
npm install
```

### Development

```bash
# Start development server
npm run dev
```

The application will be available at `http://localhost:5173`

### Build

```bash
# Create production build
npm run build
```

### Preview

```bash
# Preview production build
npm run preview
```

### Linting

```bash
# Run ESLint
npm run lint
```

## Key Concepts Demonstrated

### 1. Nested Routes
The application uses a Layout component as a parent route with child routes:
```javascript
<Route path="/" element={<Layout/>}>
  <Route path="" element={<Home/>}/>
  <Route path="about" element={<About/>}/>
  <Route path="contact" element={<Contact/>}/>
  <Route path="user/:userid" element={<User/>}/>
  <Route path="github" element={<Github/>}/>
</Route>
```

### 2. Route Loaders
Data is fetched before rendering using route loaders:
```javascript
export const githubInfoLoader = async () => {
  const response = await fetch('https://api.github.com/users/Somnath-Nandi')
  return response.json()
}
```

### 3. Dynamic Routes
URL parameters allow for dynamic content:
- `/user/:userid` - Displays user profile based on the userid parameter

### 4. Layout with Outlet
The Layout component uses `<Outlet/>` to render child routes while maintaining the header and footer:
```javascript
<Header/>
<Outlet />
<Footer/>
```

## Component Overview

### Header
- Navigation bar with links to all pages
- Active link highlighting
- Logo and CTA buttons
- Sticky positioning

### Footer
- Persistent footer across all pages

### Home
- Hero section with call-to-action
- Download button demo

### About
- About page content

### Contact
- Contact page content

### User
- Dynamic user profile page
- Receives userid from URL parameters

### Github
- Fetches real GitHub user data
- Displays followers count and avatar
- Uses route loader for data fetching

## Learning Outcomes

This project helps understand:
- ✅ Setting up React Router in a React application
- ✅ Creating nested routes and layouts
- ✅ Implementing dynamic routes with parameters
- ✅ Using route loaders for async data fetching
- ✅ Navigation with `Link` and `NavLink` components
- ✅ Building responsive UIs with Tailwind CSS
- ✅ Organizing components in a scalable structure

## Browser Support

Works with all modern browsers that support ES2020+
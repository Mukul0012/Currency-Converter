# 💱 Currency Converter

A modern and responsive **currency converter web application** built with **React, Vite, and Tailwind CSS**.

The application provides a simple interface for converting amounts between different currencies while demonstrating modern React component architecture, reusable hooks, and responsive UI development.

---

## ✨ Features

* 💱 Convert between different currencies
* 💰 Enter a custom amount for conversion
* 🔄 Select source and target currencies
* ⚡ Fast and responsive interface
* 📱 Responsive design for desktop and mobile
* 🎨 Modern UI built with Tailwind CSS
* 🧩 Reusable React components
* 🪝 Custom React hooks
* 🔥 Fast development and build process with Vite

---

## 🛠️ Tech Stack

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| **React 19**     | Frontend UI                     |
| **Vite**         | Development server & build tool |
| **Tailwind CSS** | Styling and responsive design   |
| **JavaScript**   | Application logic               |
| **ESLint**       | Code quality and linting        |

The current repository uses React 19, Vite 7, Tailwind CSS 4, and the Tailwind Vite plugin.

---

## 🏗️ Project Architecture

```text
Currency-Converter/
│
├── public/
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │
│   ├── hooks/
│   │
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

The repository currently follows a component-based React structure with dedicated `components`, `hooks`, and `assets` directories.

---

## 🔄 How It Works

```text
             ┌───────────────────┐
             │       User        │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ Enter Amount      │
             │ Select Currency   │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ Conversion Logic  │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ Calculate Result  │
             └─────────┬─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ Display Converted │
             │     Amount        │
             └───────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

* [Node.js](https://nodejs.org/)
* npm
* Git

---

### 1. Clone the Repository

```bash
git clone https://github.com/Mukul0012/Currency-Converter.git
```

```bash
cd Currency-Converter
```

---

### 2. Install Dependencies

```bash
npm install
```

---

### 3. Start the Development Server

```bash
npm run dev
```

Vite will start the local development server.

Open the URL displayed in your terminal, typically:

```text
http://localhost:5173
```

---

## 📦 Available Scripts

The project provides the following npm scripts:

### Development

```bash
npm run dev
```

Starts the Vite development server with Hot Module Replacement.

### Production Build

```bash
npm run build
```

Creates an optimized production build.

### Preview Production Build

```bash
npm run preview
```

Runs the production build locally for preview.

### Lint

```bash
npm run lint
```

Runs ESLint to identify code-quality issues.

---

## 🎨 UI & Responsive Design

The application uses **Tailwind CSS** for styling, allowing the interface to adapt to different screen sizes.

```text
Desktop
┌──────────────────────────────────────────┐
│             Currency Converter            │
│                                          │
│  Amount       From              To       │
│  ┌───────┐    ┌───────┐      ┌───────┐ │
│  │  100  │    │  USD  │  →   │  INR  │ │
│  └───────┘    └───────┘      └───────┘ │
│                                          │
│            Converted Amount              │
└──────────────────────────────────────────┘
```

The layout can be adapted for mobile devices while maintaining the core conversion workflow.

---

## ⚛️ React Concepts Demonstrated

This project provides hands-on implementation of several React concepts:

* Functional components
* Component reusability
* Props
* State management
* Event handling
* Controlled inputs
* Custom hooks
* Conditional rendering
* Component composition
* React DOM rendering

---

## 📚 Learning Objectives

This project was built to strengthen practical understanding of:

* React.js
* Modern frontend development
* Component-based architecture
* React hooks
* Tailwind CSS
* Vite
* Responsive UI development
* JavaScript event handling
* API/data integration concepts

---

## 🔮 Future Improvements

Potential improvements for future versions:

* [ ] Integrate a live exchange-rate API
* [ ] Real-time exchange rates
* [ ] Support 100+ currencies
* [ ] Currency swap button
* [ ] Conversion history
* [ ] Historical exchange-rate charts
* [ ] Favorite currencies
* [ ] Last updated exchange-rate timestamp
* [ ] Loading and error states
* [ ] Offline support
* [ ] Dark mode
* [ ] Currency search
* [ ] PWA support

---

## 🌐 Repository

**GitHub Repository**

https://github.com/Mukul0012/Currency-Converter

---

## 👨‍💻 Author

### Mukul Bhalkar

Computer Engineering Student | Full-Stack Developer

**GitHub:**
https://github.com/Mukul0012

---

## 📄 License

This project is licensed under the **ISC License**.

---

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.

---

<div align="center">

### Built with ⚛️ React + ⚡ Vite + 🎨 Tailwind CSS

</div>

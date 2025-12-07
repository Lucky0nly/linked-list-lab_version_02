# Linked List Visualizer

<div align="center">

[![GitHub Release](https://img.shields.io/badge/release-v1.0.0-blue?style=flat-square)](https://github.com/Lucky0nly/linked-list-lab_version_02/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen?style=flat-square)]()
[![Node.js](https://img.shields.io/badge/Node.js-v18+-green?style=flat-square)]()
[![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square)]()

**A modern, interactive web-based visualization tool for mastering data structures**

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [Tech Stack](#tech-stack) • [Contributing](#contributing)

</div>

---

## Overview

Linked List Visualizer is a powerful educational tool designed to help developers and students understand linked list operations in real-time. Featuring a C++ backend and a modern Next.js frontend, it provides interactive visualizations for Singly, Doubly, and Circular Linked Lists with full CRUD operations support.

## Features

✨ **Core Capabilities**
- 🔗 **Singly Linked Lists** - Linear data structure with single pointer references
- 🔄 **Doubly Linked Lists** - Bidirectional traversal with previous and next pointers
- ⭕ **Circular Linked Lists** - Connected structures with tail pointing to head
- 🎯 **Full CRUD Operations** - Create, Read, Update, and Delete nodes seamlessly
- 📊 **Real-time Visualization** - Watch operations execute with smooth animations
- 🚀 **High Performance** - C++ backend for optimized computational efficiency
- 💻 **Responsive UI** - Works flawlessly across desktop and tablet devices
- ⚡ **Instant Feedback** - See results immediately as you perform operations

## Tech Stack

<div align="center">

| Category | Technology |
|----------|-------------|
| **Backend** | ![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B) Python Flask |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js) ![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black) |
| **Runtime** | Node.js 18+ • Python 3.x |
| **Deployment** | Render • Docker Support |

</div>

## Installation

### Prerequisites

- **Node.js** (v18 or higher)
- **Python** (3.x)
- **G++ Compiler** (MinGW on Windows)
- **Git**

### Quick Start

#### 1. Clone the Repository

```bash
git clone https://github.com/Lucky0nly/linked-list-lab_version_02.git
cd linked-list-lab_version_02
```

#### 2. Start the Backend

```bash
cd backend

# Install Python dependencies (first time only)
pip install -r requirements.txt

# Launch the backend server
python app.py
```

Backend will be available at: `http://localhost:8000`

#### 3. Start the Frontend

In a new terminal:

```bash
cd frontend

# Install Node dependencies (first time only)
npm install

# Start development server
npm run dev
```

Frontend will be available at: `http://localhost:3000`

#### 4. Access the Application

Open your browser and navigate to:
```
http://localhost:3000
```

## Usage

### Basic Operations

**Insert Node**
```
1. Select list type (Singly/Doubly/Circular)
2. Choose insertion position (head/tail/index)
3. Enter node value
4. Click Insert
```

**Delete Node**
```
1. Select node index or position
2. Click Delete
3. Watch the visualization update instantly
```

**Traverse List**
```
- Forward traversal: Click next arrow
- Backward traversal: Available for doubly/circular lists
```

### API Examples

**Insert Node (Backend)**
```bash
curl -X POST http://localhost:8000/api/list/insert \
  -H "Content-Type: application/json" \
  -d '{"value": 42, "position": "tail"}'
```

**Get List State**
```bash
curl http://localhost:8000/api/list
```

## Project Structure

```
linked-list-lab_version_02/
├── backend/                    # Python Flask backend
│   ├── app.py                 # Main application entry
│   ├── core/                  # C++ executable files
│   │   ├── linked_list.cpp    # Core linked list implementation
│   │   └── main.cpp           # C++ entry point
│   ├── requirements.txt        # Python dependencies
│   └── build_backend.sh        # Build script
├── frontend/                   # Next.js React frontend
│   ├── app/                    # Next.js app directory
│   ├── components/             # React components
│   ├── lib/                    # Utility functions
│   ├── package.json            # Node dependencies
│   └── public/                 # Static assets
├── render.yaml                 # Render deployment config
├── README.md                   # This file
└── .gitignore                  # Git ignore rules
```

## Roadmap

- [x] Basic linked list visualization
- [x] Singly linked list operations
- [x] Doubly linked list support
- [x] Circular linked list support
- [ ] Advanced sorting algorithms
- [ ] Search and traversal analytics
- [ ] Performance benchmarking
- [ ] Dark mode theme
- [ ] Code export feature
- [ ] Multi-language support
- [ ] Mobile app version

## Contributing

Contributions are welcome! Follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Development Guidelines

- Follow consistent code style (Python PEP 8, JavaScript ESLint)
- Add tests for new features
- Update documentation accordingly
- Keep commits atomic and descriptive

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

## Author

**Lucky0nly**
- GitHub: [@Lucky0nly](https://github.com/Lucky0nly)
- Email: [contact via GitHub](https://github.com/Lucky0nly)

## Acknowledgments

- Built with passion for data structure visualization
- Special thanks to the open-source community
- Inspired by effective educational tools

---

<div align="center">

Made with ❤️ by Lucky0nly

[⬆ Back to top](#linked-list-visualizer)

</div>

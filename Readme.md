# Brainly

A second-brain application designed to store, organize,
and manage digital content in one place.

Built with Node.js, Express, MongoDB, and TypeScript.

## Overview

Brainly aims to simplify personal knowledge management
by providing a centralized platform for saving useful
links, resources, ideas, and information.

## Tech Stack

- Node.js
- Express.js
- TypeScript
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- Dotenv

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/rshicodes/brainly.git
cd brainly
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory.

```env
DB=your_mongodb_connection_string
```

### 4. Start the development server

```bash
npm run dev
```

## Available Scripts

| Command | Description |
|---------|-------------|
| npm run dev | Build and start the application |
| npm run build | Compile TypeScript |
| npm run start | Start the compiled application |

## Project Structure

```text
brainly/
├── src/
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── tsconfig.json
└── README.md
```

## Roadmap

- [ ] User authentication and authorization
- [ ] Save and manage digital content
- [ ] Content categorization
- [ ] Tags and filtering
- [ ] Search functionality
- [ ] Shareable second brain
- [ ] Responsive frontend
- [ ] AI-powered content summarization

## Project Status

Currently under development.

## Author

Developed by [rshicodes](https://github.com/rshicodes).

---

If you find this project interesting, consider giving it a star.
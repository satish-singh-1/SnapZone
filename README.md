# SnapZone

[![CI](https://github.com/satish-singh-1/SnapZone/actions/workflows/ci.yml/badge.svg)](https://github.com/satish-singh-1/SnapZone/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Personal photo and post storage web application built with **React**, **Vite**, **Redux Toolkit**, **Tailwind CSS**, and **Appwrite**.

## Features

- User authentication (signup, login, logout) via Appwrite Auth (src/appwrite/authServices.js)
- Create, view, edit, and manage posts & uploaded images (AddPost, EditPost, AllPosts, PostForm)
- Rich text editor integration (RTE) and Redux state slices (uthSlice, postSlice)

## Getting Started

1. Clone and install:
   ```bash
   git clone https://github.com/satish-singh-1/SnapZone.git
   cd SnapZone
   npm install
   ```
2. Copy .env.simple to .env and add your Appwrite project credentials.
3. Run locally:
   ```bash
   npm run dev
   ```

## License

Licensed under the [MIT License](LICENSE).
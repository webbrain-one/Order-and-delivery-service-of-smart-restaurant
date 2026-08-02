

# Order and Delivery Service of Smart Restaurant

## 📖 Description
A real-time order and delivery management system designed for smart restaurants. The platform provides a web-based management dashboard for staff to monitor and control delivery robots, alongside a dedicated robot client interface. It leverages WebRTC for live video streaming and Socket.io for real-time signaling, enabling seamless remote communication, voice interaction, and state synchronization between the management center and autonomous delivery robots.

## ✨ Features
- 🔍 **Real-time Robot Monitoring:** Management dashboard with live video feeds from connected delivery robots
- 📡 **WebRTC Signaling:** Custom signaling implementation using Socket.io for low-latency peer-to-peer video/audio streams
- 🎙️ **Voice Interaction:** Robot client supports speech recognition and text-to-speech for hands-free order processing
- 📦 **Modular Architecture:** Separated modules for management platform, robot UI, and their respective backend servers
- 🛡️ **TypeScript & Modern Tooling:** Built with strict TypeScript, Vite, and Express for maintainability and performance
- ⚙️ **Auto-configuration:** Server configurations auto-generate on first run

## 🛠 Tech Stack
| Component | Technologies |
|-----------|-------------|
| **Frontend (Management & Robot UI)** | React, TypeScript, Vite, Ant Design, WebRTC, Socket.io-client |
| **Backend (Signaling & API Servers)** | Node.js, Express, Socket.io, TypeScript |
| **Real-time Communication** | WebRTC (`RTCPeerConnection`), Socket.io |
| **Voice Processing** | Web Speech API via `react-speech-recognition` |
| **Styling** | LESS, Ant Design CSS |

## 📁 Project Structure
```
├── managePlatform/   # Management dashboard frontend (React + Vite)
├── manageServer/     # Management signaling server (Express + Socket.io)
├── robWeb/           # Robot client interface frontend (React + Vite)
└── robServer/        # Robot backend server (Express)
```

## 🚀 Installation & Setup
Prerequisites: `Node.js` (v14+), `npm` (or yarn/pnpm)

1. **Clone the repository**
   ```bash
   git clone https://github.com/Adxiong/Order-and-delivery-service-of-smart-restaurant.git
   cd Order-and-delivery-service-of-smart-restaurant
   ```

2. **Install dependencies for each module**
   ```bash
   # Management Frontend
   cd managePlatform && npm install
   cd ../

   # Management Server
   cd manageServer && npm install
   cd ../

   # Robot Frontend
   cd robWeb && npm install
   cd ../

   # Robot Server
   cd robServer && npm install
   cd ../
   ```

## 💡 Usage

### Management Platform
1. Start the signaling server:
   ```bash
   cd manageServer
   npm run build && node dist/app.js
   # or for development: npx ts-node src/app.ts
   ```
   Server defaults to port `8000`.

2. Start the management dashboard:
   ```bash
   cd managePlatform
   npm run dev
   ```
   Dashboard defaults to `http://localhost:5173` (Vite default).

### Robot Client
1. Start the robot backend server:
   ```bash
   cd robServer
   npm run build && node dist/app.js
   # or for development: npx ts-node src/app.ts
   ```

2. Start the robot interface:
   ```bash
   cd robWeb
   npm run dev
   ```
   Interface defaults to `http://localhost:5173` (ensure different port in `vite.config.ts` if running alongside management frontend).

3. **First-time setup in Robot UI:** Click the settings icon to configure the robot nickname and signal server address.

## ⚙️ Configuration Notes
- **Server Port:** Both `manageServer` and `robServer` auto-generate a `.config` JSON file in their root directories. Edit this file to change the listening port.
- **WebRTC TURN/STUN:** TURN server credentials are currently hardcoded in the frontend files for development/demo purposes. Update them in:
  - `managePlatform/src/pages/robots/index.tsx`
  - `robWeb/src/pages/main/index.tsx`
- **CORS & Sessions:** Configured via `cors`, `cookie-parser`, and `express-session` in backend `app.ts` files.

## 📜 License
This project is licensed under the MIT License. See `LICENSE` for details.

## 👤 Author
**Adxiong**  
*Smart Restaurant Delivery System Developer*

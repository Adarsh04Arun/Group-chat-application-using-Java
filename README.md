# Multi-Client Group Chat Application

A robust, real-time communication platform built using Java. This application leverages multi-threading and socket programming to allow multiple users to interact in a shared virtual environment through a custom-built GUI.

## 🚀 Features
- **Real-time Broadcasting:** Messages sent by one client are instantly distributed to all connected users.
- **Multi-threaded Architecture:** Supports simultaneous connections by handling each client on a separate thread to prevent UI blocking.
- **Custom Java Swing UI:** A polished user interface featuring custom rounded borders, profile icons, and an interactive message pane.
- **Dynamic User Creation:** Integrated login/user creation module to manage individual client sessions.

## 🛠️ Tech Stack
- **Language:** Java
- **Networking:** Java Sockets (TCP/IP)
- **GUI Framework:** Java Swing, AWT
- **Concurrency:** Java Multi-threading

## 🏗️ Architecture
The application follows a **Client-Server Architecture**:
1. **Server:** Listens for incoming socket connections and manages a list of active clients. It acts as the central hub for message broadcasting.
2. **Client:** Connects to the server, allows users to input text, and displays the global chat stream.
3. **Threading:** Each new client connection triggers a new thread on the server side to listen for messages without interrupting the main server process.

## 📦 Getting Started
### Prerequisites
- Java Development Kit (JDK) 8 or higher.

### Installation & Execution
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Adarsh04Arun/group-chat-application-using-java.git](https://github.com/Adarsh04Arun/group-chat-application-using-java.git)

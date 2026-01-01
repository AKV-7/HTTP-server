# HTTP-Server

A lightweight HTTP web server built from scratch in C++ using raw socket programming.

## 🚀 Features

- **Pure C++ Implementation** - No third-party HTTP libraries
- **TCP/IP Socket Programming** - Built using low-level socket APIs
- **Object-Oriented Design** - Clean class hierarchy for sockets and servers
- **Windows Compatible** - Uses Winsock2 for Windows support

## 📁 Project Structure

```
├── hdelibc-networking.hpp    # Main networking header
├── Sockets/                  # Socket abstraction layer
│   ├── SimpleSocket          # Base socket class
│   ├── BindingSocket         # Socket binding implementation
│   ├── ListeningSocket       # Server-side listening socket
│   └── ConnectingSocket      # Client-side connecting socket
└── Servers/                  # Server implementations
    ├── SimpleServer          # Abstract server base class
    └── TestServer            # Example HTTP server
```

## 🛠️ How It Works

1. **SimpleSocket** - Creates and configures a TCP socket with address/port
2. **BindingSocket** - Binds the socket to a network interface
3. **ListeningSocket** - Listens for incoming client connections
4. **SimpleServer** - Implements the accept → handle → respond loop

## 🏃 Quick Start

```cpp
// TestServer runs on port 80
PROTO::TestServer server;  // Automatically launches and listens
```

The server will:
- Accept incoming HTTP connections
- Read client requests into a buffer
- Send back a response message

## 📋 Requirements

- C++ compiler with C++11 support
- Windows: Winsock2 library (`ws2_32.lib`)
- Linux/macOS: Standard socket libraries

## 📝 License

Open source - feel free to use and modify.

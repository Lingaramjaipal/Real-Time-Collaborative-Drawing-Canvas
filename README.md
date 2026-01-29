# Real-Time Collaborative Drawing Canvas

## 📋 Assignment Overview

Build a multi-user drawing application where multiple people can draw simultaneously on the same canvas with real-time synchronization.

## 🎯 Core Requirements

### **Frontend Features**

- **Drawing Tools**: Brush, eraser, different colors, stroke width adjustment
- **Real-time Sync**: See other users' drawings as they draw (not after they finish)
- **User Indicators**: Show where other users are currently drawing (cursor positions)
- **Conflict Resolution**: Handle when multiple users draw in overlapping areas
- **Undo/Redo**: Works globally across all users (tricky part!)
- **User Management**: Show who's online, assign colors to users

### **Technical Stack**

- **Frontend**: Any frontend framework of your choice.
- **Backend**: Node.js + WebSockets (Socket.io or native WebSockets)
- **No drawing libraries** - implement canvas operations yourself

## 🔧 Technical Challenges (What We're Really Testing)

### **1. Canvas Mastery**

javascript

`*// We expect to see efficient canvas operations like:*
- Path optimization for smooth drawing
- Layer management for undo/redo
- Efficient redrawing strategies
- Handle high-frequency mouse events`

### **2. Real-time Architecture**

javascript

`*// Event streaming strategy:*
- How do you serialize drawing data?
- Batching vs. individual stroke events
- Handling network latency
- Client-side prediction`

### **3. State Synchronization**

javascript

`*// The hard part - global undo/redo:*
- How do you maintain operation history across users?
- Conflict resolution when User A undoes User B's action
- Maintaining canvas state consistency
```

## 📁 Submission Structure (example for node js + html + css

### **Required Files**
```
collaborative-canvas/
├── client/
│   ├── index.html
│   ├── style.css
│   ├── canvas.js/ts          # Canvas drawing logic
│   ├── websocket.js/ts       # WebSocket client
│   └── main.js/ts           # App initialization
├── server/
│   ├── server.js/ts         # Express + WebSocket server
│   ├── rooms.js/ts          # Room management
│   └── drawing-state.js/ts  # Canvas state management
├── package.json
├── README.md
└── ARCHITECTURE.md          # Required!`

### **Documentation Requirements**

### **README.md Must Include:**

- Setup instructions (should work with `npm install && npm start`)
- How to test with multiple users
- Known limitations/bugs
- Time spent on the project

### **ARCHITECTURE.md Must Include:**

- **Data Flow Diagram**: How drawing events flow from user to canvas
- **WebSocket Protocol**: What messages you send/receive
- **Undo/Redo Strategy**: How you handle global operations
- **Performance Decisions**: Why you chose specific optimizations
- **Conflict Resolution**: How you handle simultaneous drawing

## 🎯 Evaluation Criteria (Weighted)

### **Technical Implementation (40%)**

- Canvas operations efficiency
- WebSocket implementation quality
- Code organization and TypeScript usage
- Error handling and edge cases

### **Real-time Features (30%)**

- Smoothness of real-time drawing
- Accuracy of synchronization
- Handling of network issues
- User experience during high activity

### **Advanced Features (20%)**

- Global undo/redo implementation
- Conflict resolution strategy
- Performance under load (multiple users)
- Creative problem-solving approaches

### **Code Quality (10%)**

- Clean, readable code
- Proper separation of concerns
- Documentation and comments
- Git history (meaningful commits)


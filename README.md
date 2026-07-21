# LogiCore - Advanced Network Optimization & Multi-Phase Logistics Engine

LogiCore is a professional, high-fidelity logistics simulation system built with **Spring Boot** and **React**. It visualizes the entire lifecycle of a package voyage—from national inter-city transit to high-precision urban "last-mile" delivery.

---

## 🌟 My Contribution: Phase 1 (Inter-City Network)

This project was developed as a group initiative. **My sole contribution and responsibility was the complete design, implementation, and optimization of Phase 1: Inter-City Network.**

### Phase 1 Highlights:
- **Objective**: Nationwide route optimization between major hubs (e.g., Delhi, Mumbai, Bengaluru).
- **Advanced DSA Used**: Implemented complex graph algorithms including **Dijkstra, A*, Bellman-Ford, and Floyd-Warshall** to calculate the most efficient transit paths.
- **Real-Time System Implementation**: Engineered the system to continuously recompute the shortest/least-cost path utilizing live order and node status.
- **Visual Analytics**: Designed the logic to compare algorithm performance per order, visualize explored nodes in real-time, and trace the optimal route across the national map.
- **Industry Reference**: Modeled the network balancing and line-haul planning based on industry standards used by Amazon and FedEx (graph shortest path + heuristics).

---

## 🚀 Key Simulation Phases

The overall system is structured into **three definitive phases** of logistics evolution:

### 1. Phase 1: National Inter-City Network (My Contribution)
- **Tech**: Dijkstra/Bellman-Ford/A*/Floyd-Warshall algorithms on a weighted national graph.
- **Visuals**: Animated SVG hub-and-spoke visualization with real-time telemetry.

### 2. Phase 2: Intra-City Last-Mile & Multi-Stop Delivery
- **Objective**: High-fidelity urban distribution within a specific city.
- **Tech**: Greedy Nearest-Neighbor (TSP) algorithm, OSRM road geometry, and Haversine distance.

### 3. Phase 3: End-to-End Mission Journey
- **Objective**: The synchronized integration of Phase 1 and Phase 2.
- **Persistence**: Uses a "Session Bridge" (localStorage) to link national routing results directly into the local city delivery map.

---

## 🛠 Technology Stack

### Backend
- **Java 17 / Spring Boot 3.3.5**: Core simulation engine.
- **Graph Algorithms**: Dijkstra, A*, Bellman-Ford, Floyd-Warshall, and Greedy TSP.
- **Telemetry**: STOMP over WebSockets for live status streaming.
- **Data Integration**: External OSRM API for road-accurate GPS coordinate fetching.

### Frontend
- **React 18 / Vite**: Ultra-fast, modular Mission Control dashboard.
- **Leaflet.js**: Geospatial rendering for city-scale delivery.
- **Vanilla CSS**: Premium "Aesthetic Dashboard" design system with glassmorphism and smooth animations.

---

## ⚙️ Quick Start

### 1. Backend
```powershell
cd backend
mvn clean install
mvn spring-boot:run
```
Started at `http://localhost:8081`.

### 2. Frontend
```powershell
cd frontend
npm install
npm run dev
```
Started at `http://localhost:5173`.

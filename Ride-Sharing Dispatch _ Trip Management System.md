# DSA Semester Project  
## Ride-Sharing Dispatch & Trip Management System

---

## 📌 Project Overview
This project focuses on designing and implementing an **in-memory ride-sharing system** similar to platforms such as **Uber** or **Careem**. While the problem domain is familiar, the internal implementation requires **advanced data structures**, **careful state management**, and **rollback handling**.

---

## 🎯 Objective
The objective of this project is to enhance understanding of:
- Graphs and shortest path algorithms  
- State machines and lifecycle enforcement  
- Rollback mechanisms  
- Modular software design using **custom data structures**

Students will also learn effective collaboration and **responsible use of AI tools**.

---

## 👥 Team Structure
- **2-student group project**
- Both students are responsible for:
  - System integration  
  - Testing  
  - Documentation  

---

## 🧠 System Overview
The system simulates a ride-sharing service where:
- Riders request trips
- Drivers are assigned based on proximity
- Trips follow a well-defined lifecycle
- Trips can be cancelled or rolled back
- A complete trip history is maintained for analytics

---

## ⚙️ Core Functional Requirements

### 1. Zone-Based City Partitioning
- City represented as a **weighted graph**
- City divided into **zones / sectors**
  - **Nodes** → Locations  
  - **Edges** → Roads with distance  
- Implement:
  - Shortest path algorithm  
  - Custom adjacency structure  

---

### 2. Driver and Rider Management

#### Drivers
- Location  
- Availability  

#### Riders
- Pickup point  
- Drop-off point  

#### Driver Assignment Rules
- Drivers are assigned primarily **within their zone**
- **Cross-zone assignments** incur higher cost  

---

### 3. Trip Lifecycle State Management
Each trip transitions through a strict lifecycle:

#### Normal Flow
# DSA Semester Project  
## Ride-Sharing Dispatch & Trip Management System

---

## 📌 Project Overview
This project focuses on designing and implementing an **in-memory ride-sharing system** similar to platforms such as **Uber** or **Careem**. While the problem domain is familiar, the internal implementation requires **advanced data structures**, **careful state management**, and **rollback handling**.

---

## 🎯 Objective
The objective of this project is to enhance understanding of:
- Graphs and shortest path algorithms  
- State machines and lifecycle enforcement  
- Rollback mechanisms  
- Modular software design using **custom data structures**

Students will also learn effective collaboration and **responsible use of AI tools**.

---

## 👥 Team Structure
- **2-student group project**
- Both students are responsible for:
  - System integration  
  - Testing  
  - Documentation  

---

## 🧠 System Overview
The system simulates a ride-sharing service where:
- Riders request trips
- Drivers are assigned based on proximity
- Trips follow a well-defined lifecycle
- Trips can be cancelled or rolled back
- A complete trip history is maintained for analytics

---

## ⚙️ Core Functional Requirements

### 1. Zone-Based City Partitioning
- City represented as a **weighted graph**
- City divided into **zones / sectors**
  - **Nodes** → Locations  
  - **Edges** → Roads with distance  
- Implement:
  - Shortest path algorithm  
  - Custom adjacency structure  

---

### 2. Driver and Rider Management

#### Drivers
- Location  
- Availability  

#### Riders
- Pickup point  
- Drop-off point  

#### Driver Assignment Rules
- Drivers are assigned primarily **within their zone**
- **Cross-zone assignments** incur higher cost  

---

### 3. Trip Lifecycle State Management
Each trip transitions through a strict lifecycle:

#### Normal Flow

# Chat API

A backend messaging and chat service built as part of the **freeCodeCamp Back End Development and APIs** curriculum, supporting sending, retrieving, and managing chat messages through REST endpoints and/or real-time events.

## Overview

This project demonstrates backend communication patterns for chat applications, including handling incoming messages, validating sender and content fields, storing or listing conversation history, managing error states, and returning structured JSON responses *(alongside WebSocket/real-time updates if enabled)*.

## Key Features

* **Send & Retrieve Messages:** Post new chat messages and fetch message history cleanly via API endpoints.
* **Real-Time / Event Support** *(if implemented)*: Broadcasts new messages or connection updates to connected clients.
* **Input Validation & Error Handling:** Checks for missing or empty message fields and returns clear HTTP status codes (`200`, `201`, `400`, `404`) and error messages.
* **Structured JSON Payloads:** Predictable message objects ready for frontend clients, automated tests, or API consumers.

## Tech Stack

* **Node.js** & **Express** — Server runtime, routing, and request middleware.
* **Real-Time / Storage** *(e.g., WebSockets / `ws`, in-memory array, JSON file, or database)* — Message delivery and persistence.
* **REST API / JSON** — Request and response data format.
* **Git & GitHub** — Version control and repository hosting.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/has-dev11/fCC-Backend-Chat-API.git](https://github.com/has-dev11/fCC-Backend-Chat-API.git)
   cd fCC-Backend-Chat-API
   

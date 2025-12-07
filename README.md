# Methane Guard

**Methane Guard** is a comprehensive real-time methane leak monitoring and detection system designed to protect infrastructure and the environment. By combining satellite-based AI detection with an interactive operational dashboard, it enables rapid response to potential methane leaks.

## Overview

The system processes high-resolution satellite imagery (e.g., from Sentinel-5P) using AI to detect methane plumes. These detections are instantly pushed to a live operations dashboard where operators can visualize the data on a map, dispatch inspection teams, and manage the lifecycle of a leak alert.

### Key Features

*   **Live Satellite Monitoring**: Integration with satellite feeds for continuous surveillance.
*   **AI-Powered Detection**: Automated analysis of imagery to identify methane visual signatures.
*   **Real-time Alerts**: WebSocket-based notification system that pushes alerts to the dashboard instantly.
*   **Interactive Command Center**: A map-based dashboard for visualizing leaks, severity zones, and inspection status.
*   **Workflow Management**: Tools to dispatch teams, verify leaks, and flag false positives.

## System Architecture

The project is divided into two main components. Please refer to their respective documentation for detailed technical setup and development guides.

### [Backend](./Backend/README.md)
The core logic engine built with **Spring Boot**.
*   **Responsibilities**: API endpoints, AI processing orchestration, WebSocket message brokerage, and data persistence (SQLite).
*   **Tech Stack**: Java 17, Spring Boot, SQLite, Gradle.

### [Frontend](./Frontend/README.md)
The operator's interface built with **Vanilla JavaScript**.
*   **Responsibilities**: Rendering the interactive map, displaying real-time alerts, and capturing operator actions.
*   **Tech Stack**: HTML5, CSS3, JavaScript (ES6+), Leaflet.js, Chart.js.

### [ML](./ML/README.md)
The methane detection engine.
*   **Responsibilities**: Segmentation of methane plumes from hyperspectral data.
*   **Tech Stack**: PyTorch, PyTorch Lightning, Hydra, Segmentation Models PyTorch.

## Getting Started

To run the full system locally, you will need to start both the backend and frontend services.

1.  **Start the Backend**:
    Navigate to the `Backend` directory and run:
    ```bash
    ./gradlew bootRun
    ```
    The API will be available at `http://localhost:8080`.

2.  **Start the Frontend**:
    Simply open the `Frontend/index.html` file in a modern web browser, or serve it using a lightweight HTTP server (e.g., VS Code Live Server or Python `http.server`).

3.  **Access the Dashboard**:
    The application will connect to the local backend (by default) and start receiving data.

## Documentation

*   [Backend Documentation](./Backend/README.md) - API endpoints, definitions, and server configuration.
*   [Frontend Documentation](./Frontend/README.md) - UI metrics, map configuration, and client-side logic.
*   [ML Documentation](./ML/README.md) - Training, configuration, and model details.

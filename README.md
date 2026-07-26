# KSP-Hackathon-Entry-Unity-Knights
# KSP SmartSight - AI-Driven Crime Intelligence Platform

## Overview
KSP SmartSight is a prototype designed for the Karnataka State Police (SCRB) to eliminate data silos. It features an interactive spatiotemporal map, a side-by-side AI comparative FIR engine, and simulates real-time data ingestion using OCR and RAG vector search.

## Technology Stack
* **Frontend UI:** HTML5, Tailwind CSS, Leaflet.js (Mapbox)
* **Backend & AI Ecosystem (Simulated via Catalyst):** 
  * Zoho Catalyst Web Client Hosting
  * Zoho Catalyst Zia Services (OCR & Translation)
  * Zoho Catalyst QuickML (RAG Search)
  * Zoho Catalyst Data Store & Serverless Functions

## Setup and Execution Instructions
This prototype is currently built as a standalone frontend web client to demonstrate the UI/UX and workflows of the proposed Catalyst architecture.

1. **Clone the repository:**
   `git clone https://github.com/[Your-Username]/[Your-Repo-Name].git`
2. **Execution:**
   Since this is a static web client prototype, no complex Node/Python environment is required for this specific UI demo.
   Simply open the `index.html` file in any modern web browser (Google Chrome, Microsoft Edge, Safari).
3. **Using the Prototype:**
   * Navigate using the top tabs to view the SCRB Command Center.
   * Click "Simulate FIR Upload" in the Ingestion tab to see the simulated Zia OCR pipeline flow.

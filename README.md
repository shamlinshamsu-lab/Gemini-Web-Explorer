# Gemini-Web-Explorer

This is a minimalist, single-file web application demonstrating real-time knowledge generation using the Gemini API with Google Search Grounding. It allows users to ask questions requiring up-to-date information, and the AI provides a concise, grounded summary along with the web sources it used.
The entire application—HTML structure, Tailwind CSS styling, and JavaScript logic—is contained within the single index.html file, making it incredibly easy to deploy as a static site.

🚀 Features
Real-time Answers: Utilizes Google Search grounding to ensure responses are based on the latest available web data.
Source Citations: Automatically extracts and displays the original web sources used by the model for transparency and verification.
Single-File Simplicity: The entire project is housed in one index.html file.
Fully Responsive: Built with Tailwind CSS for optimal viewing on desktop, tablet, and mobile devices.
Robust API Handling: Includes exponential backoff for network resilience and comprehensive error handling.

🛠️ Technology Stack
Frontend: HTML5
Styling: Tailwind CSS (via CDN)
Logic: Vanilla JavaScript (ES Modules)
AI Backend: Gemini API (gemini-2.5-flash-preview-09-2025)
Data Grounding: Google Search Tool

📦 Usage and Deployment
1. Local Setup
Since this is a single .html file, you can run it directly:
Clone this repository.
Open index.html in any modern web browser.
2. Deployment via GitHub Pages
This is the fastest way to host your demo publicly:
Upload the index.html file to the root of your GitHub repository.
Go to your repository settings on GitHub.
Navigate to the Pages section.
Under Build and deployment, select Deploy from a branch and choose your main branch (e.g., main or master) and the /root folder.
Save the changes. GitHub will deploy your project, and the live link will be available shortly.
3. API Key Management
The provided JavaScript code uses an empty const apiKey = "";. This is designed for environments (like Canvas/Code Editors) that automatically inject the necessary API key during runtime.
If you are running this locally or deploying it on a standard server, you will need to manage the API key yourself, typically by securing it and passing it to the generateAIContent function. Do not hardcode your private API key directly in the public index.html file on a live server.

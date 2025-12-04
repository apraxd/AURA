⚡ AURA AI Ultimate — The Zero-Backend Web Assistant

AURA AI is a cutting-edge, ultra-high-performance AI chat interface engineered entirely within a single, self-contained HTML file. It showcases a fusion of advanced client-side web technologies (OCR, Streaming API integration, Web Speech) and a hyper-polished "Glass & Neon" aesthetic, resulting in an app-like experience with zero server overhead.

Creator: Apratim Mrinal  
Core Model: openai/gpt-oss-120b (via Groq API)

🔥 Key Features & Technology Stack

Feature: 🚀 Single-File Architecture  
Description: The entire application—UI, logic, state management, and libraries—is contained within index.html.  
Technologies Used: HTML5, CSS3 (Custom Glassmorphism), Native JavaScript  

Feature: ⚡ Real-Time Streaming  
Description: Fetches responses from the Groq API using fetch and streams text back to the user character-by-character for a zero-latency feel.  
Technologies Used: Groq API, JavaScript Streams, Fetch API  

Feature: 📱 Full Responsiveness  
Description: Fully optimized for Desktop, Tablet, and Mobile, featuring a smooth, off-canvas sidebar and adaptive layout elements.  
Technologies Used: CSS Grid, Flexbox, Media Queries  

Feature: 🌐 Live Web Search  
Description: Provides up-to-date information by querying multiple external web sources (DuckDuckGo and Wikipedia) directly from the browser.  
Technologies Used: DuckDuckGo Instant Answer API, Wikipedia REST API  

Feature: 📄 Client-Side Analysis  
Description: Processes user-uploaded files for text extraction.  
Technologies Used: tesseract.js (OCR), pdf.js (PDF), mammoth.js (DOCX), FileReader  

Feature: 🗣️ Voice I/O  
Description: Supports both microphone input (Speech-to-Text) and spoken replies (Text-to-Speech).  
Technologies Used: Web Speech API (SpeechRecognition, SpeechSynthesis)  

Feature: 🔒 Local Persistence  
Description: User accounts, settings, and API keys are stored securely (hashed or locally) in the browser's localStorage for privacy.  
Technologies Used: localStorage  

Feature: 🎨 Advanced UI/UX  
Description: Features a beautiful, interactive home dashboard, smart auto-scroll locking, and a polished Glassmorphism aesthetic.  
Technologies Used: Custom CSS, Inter Font, Font Awesome  

⚙️ Setup and Configuration

Since AURA AI is a single file, setup is immediate:

1. Download:
   Save the entire code block as a file named index.html.

2. Open:
   Double-click index.html and open it in any modern web browser (Chrome, Firefox, Safari).

3. Login/Register:
   Create a mock account (client-side only).

4. API Key:
   Navigate to Settings (⚙️) and paste your Groq API Key.

🌍 Running Web Search

Web search is enabled by clicking the 🌐 button.  
It automatically attempts to use DuckDuckGo and Wikipedia for reliable, serverless live data retrieval.

💡 How to Use the Advanced Features

1. Auto-Scroll Control

- For long answers, the chat dynamically scrolls with the text.
- Smart Scroll: Auto-scroll pauses if you manually scroll up to read history.
- Lock Scroll: Click the 🔓 button in the input bar to lock the scroll, forcing the view to the bottom even during lengthy output generation.

2. Dashboard Interaction

- The Home Screen displays helpful starter cards (e.g., "Web Search for the latest tech news").
- Clicking a card will either pre-populate the text input or execute an action instantly.

3. Export Chat

- Use the Export Chat button in the sidebar to download your current session history as a neatly formatted Markdown file (.md).

4. File Upload (OCR & Document Analysis)

- Use the 📎 button to upload files.
- AURA extracts the text and injects it into the next prompt's system context.
- This enables the model to summarize, analyze, or answer questions based on the document's content.

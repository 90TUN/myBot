# myBot 🤖

**myBot** is a modern React-based AI chatbot application powered by the Cohere API. It provides an interactive chat interface complete with real-time response typing simulation, syntax-highlighted code blocks, context-aware conversations, and message saving capabilities.

---

## ✨ Features

- **🤖 AI-Powered Chat**: Seamless integration with the Cohere API (`command-xlarge-nightly` model) for intelligent, context-aware responses.
- **✍️ Typing Simulation**: Smooth typing animation for AI bot responses to deliver a natural chat feel.
- **💻 Code Syntax Highlighting**: Automatic formatting and syntax highlighting for code snippets using `react-syntax-highlighter` (Prism Twilight theme).
- **🧠 Context Preservation & Pinning**: Maintains dynamic conversation history and allows pinning specific messages as reference context.
- **📋 One-Click Copy**: Copy bot responses or generated code blocks directly to your clipboard.
- **🎨 Custom Styling & Animations**: Styled user interface with responsive elements and smooth auto-scrolling to the latest message.

---

## 🛠️ Tech Stack

- **Frontend**: React 18
- **HTTP Client**: Axios
- **AI Integration**: Cohere API
- **Code Highlighting**: `react-syntax-highlighter` (Prism)
- **Animations**: `@dotlottie/player-component`
- **Styling**: Custom CSS (`src/style.css`)

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (v14+ recommended)
- `npm` (comes with Node.js)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd myBot
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the root directory and add your Cohere API key:
   ```env
   REACT_APP_COHERE_API_KEY=your_cohere_api_key_here
   ```

4. **Start the development server:**
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) to view the application in your browser.

---

## 📁 Project Structure

```text
myBot/
├── public/              # Static public assets
├── src/
│   ├── App.js           # Main application entry component
│   ├── Chat.js          # Main Chat UI and Cohere API logic
│   ├── style.css        # Custom application styling
│   └── index.js         # React DOM rendering entry
├── .gitignore
├── package.json         # Project metadata and dependencies
└── README.md            # Project documentation
```

---

## 📜 Available Scripts

In the project directory, you can run:

- `npm start`: Runs the app in development mode.
- `npm test`: Launches the test runner.
- `npm run build`: Builds the app for production to the `build` folder.
- `npm run eject`: Ejects project dependencies and configuration files.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).


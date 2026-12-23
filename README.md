# ITS_v1 — Education QA System

A lightweight, locally running education question-answering prototype built with **Node.js**, **Express**, **Transformers.js**, and **LaMini-T5-61M**.

ITS_v1 provides a simple browser-based interface for submitting questions and receiving generated responses from a locally hosted text-to-text generation model. The frontend communicates with the backend through an HTTP API, so no external hosted LLM API key is required.

> **Experimental prototype.** Generated answers may be inaccurate, incomplete, or outdated. Always verify responses before using them in teaching, learning, assessment, or other consequential settings.

---

## 📖 Table of Contents

- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Requirements](#-requirements)
- [Quick Start](#-quick-start)
- [Usage](#-usage)
- [Model](#-model)
- [Project Structure](#-project-structure)
- [API Reference](#-api-reference)
- [Troubleshooting](#-troubleshooting)
- [References](#-references)
- [License](#-license)

---

## ✨ Features

- **Browser-based Q&A interface** for entering questions and viewing generated responses.
- **Local model inference** using Transformers.js.
- **Express backend** with a text-generation API endpoint.
- **Lightweight frontend** built with HTML, Bootstrap, and jQuery.
- **No hosted LLM API key required** for the current implementation.
- **Simple local deployment** with separate frontend and backend services.

---

## 🏗️ System Architecture

The application consists of two local services:

| Component | Technology | Local Address | Role |
|---|---|---|---|
| Frontend | HTML, Bootstrap, jQuery, `http-server` | `http://localhost:8080` | Provides the input form and displays generated responses |
| Backend | Node.js, Express, CORS, Transformers.js | `http://localhost:3000` | Loads the model and processes submitted text |
| Model | `Xenova/LaMini-T5-61M` | Downloaded and cached by Transformers.js | Generates a response from the submitted text |

The frontend sends a JSON request to the backend:

```http
POST http://localhost:3000/submit_content
```

The request body contains a `text_content` field. The backend passes this text to the model and returns the generated result as JSON.

```text
Browser
   │
   │  POST /submit_content
   ▼
Express Backend
   │
   │  text2text-generation
   ▼
LaMini-T5-61M
```

---

## 🧰 Requirements

Before running the project, ensure that the following are installed:

- **Node.js and npm**
- A modern web browser
- Internet access for:
  - Installing npm dependencies
  - Downloading the model files on first run

Download Node.js from the official website:

```text
https://nodejs.org/en/download/
```

The original project was tested in a local Node.js workflow. Exact startup time and performance may vary depending on the operating system, Node.js version, CPU, memory, and network connection.

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Harmenlv/ITS_v1.git
cd ITS_v1
```

### 2. Install Dependencies

```bash
npm install @xenova/transformers
npm install express cors
npm install --global http-server
```

If you prefer not to install `http-server` globally, install it as a development dependency:

```bash
npm install --save-dev http-server
```

### 3. Start the Backend

Open a terminal in the project directory and run:

```bash
node ./server.mjs
```

On the first run, Transformers.js may download the model files. Startup time depends on the network connection and computer performance.

Wait until the terminal displays:

```text
Server is running on http://localhost:3000
```

Do not submit a question before the backend has finished starting.

### 4. Start the Frontend

Open a second terminal in the same project directory and run:

```bash
http-server -a localhost
```

Then open the frontend in your browser:

```text
http://localhost:8080
```

Keep both terminals running while using the application:

- **Terminal 1:** `node ./server.mjs`
- **Terminal 2:** `http-server -a localhost`

The browser interface is served on port `8080`, while the backend API runs on port `3000`. Users normally do not need to open the backend address directly.

### Startup Screenshot

The following screenshot shows the backend terminal after the server has started:

```markdown
![Backend startup example](img/start.jpg)
```

---

## 📝 Usage

1. Open `http://localhost:8080` in your browser.
2. Enter a question or text prompt in the input field.
3. Click **Submit**.
4. Wait for the backend model to generate a response.
5. Review the generated output displayed on the page.

### Example Output

```markdown
![Example generated response](img/outcome.jpg)
```

The quality and relevance of the generated response depend on the input text, prompt format, and the capabilities of the selected model.

---

## 🤖 Model

The backend uses the following model through Transformers.js:

| Setting | Value |
|---|---|
| Model | `Xenova/LaMini-T5-61M` |
| Task | `text2text-generation` |
| Maximum generated tokens | `200` |

The model is loaded when the backend starts. Model files may be downloaded and cached locally by the Transformers.js runtime.

This project does **not** currently call the OpenAI API or another hosted LLM API.

---

## 📁 Project Structure

```text
ITS_v1/
├── assets/
│   ├── bootstrap/
│   │   ├── css/
│   │   │   └── bootstrap.min.css
│   │   └── js/
│   │       └── bootstrap.min.js
│   └── js/
│       └── submit_text.js
├── img/
│   ├── start.jpg
│   └── outcome.jpg
├── index.html
├── server.mjs
└── README.md
```

---

## 🔌 API Reference

### `POST /submit_content`

Submits text to the local model and returns the generated response.

#### Request Body

```json
{
  "text_content": "Enter your question or prompt here."
}
```

#### Successful Response

```json
{
  "message": [
    {
      "generated_text": "Generated response text"
    }
  ],
  "status": "success"
}
```

The exact generated text may vary depending on the input and model behavior.

---

## 🛠️ Troubleshooting

### The page opens, but submitting a question fails

Check the following:

1. The backend terminal is still running.
2. The backend has printed:

   ```text
   Server is running on http://localhost:3000
   ```

3. The frontend is opened at:

   ```text
   http://localhost:8080
   ```

4. The browser developer console and backend terminal do not contain error messages.

### The backend takes a long time to start

The model may be downloading on the first run. Check your internet connection and wait for the model-loading process to finish. Startup time varies with network speed and hardware.

### `http-server` is not recognized

If `http-server` was installed globally, verify that npm’s global binary directory is included in your system `PATH`.

Alternatively, install it locally and run it with:

```bash
npx http-server -a localhost
```

### A port is already in use

Stop the process using port `3000` or `8080`, or update the corresponding port configuration in the project.

---

## 🔗 References

- [Transformers.js](https://github.com/xenova/transformers.js)
- [Node.js](https://nodejs.org/)
- [NodeSource Distributions](https://github.com/nodesource/distributions)

---

## 📜 License

No license has been specified for this repository yet.

Before selecting a license, confirm the ownership and redistribution terms of:

- The project source code
- Bundled third-party assets
- Model files and model distribution terms

---

## ⚠️ Disclaimer

This project is provided for educational and experimental purposes only. Generated responses may contain errors or unsupported claims. Users should verify all outputs before relying on them in teaching, learning, assessment, or other consequential applications.

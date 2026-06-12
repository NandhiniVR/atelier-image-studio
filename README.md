# 🎨 Atelier – AI Image Generation Studio

Atelier is an AI-powered web application that transforms text prompts into stunning AI-generated images. Built with modern web technologies, Atelier provides a clean and intuitive interface for experimenting with image generation models, customizing prompts, and downloading creative results.

🌐 **Live Demo:** https://atelierstudioai.lovable.app/

---

## 🚀 Features

* 📝 **Text-to-Image Generation** – Create images from natural language prompts.
* 💡 **Prompt Suggestions** – Get inspiration when you're unsure what to generate.
* 🚫 **Negative Prompts** – Exclude unwanted elements from generated images.
* ⚙️ **Customizable Parameters** – Adjust generation settings for better control.
* 🔄 **Multiple Model Selection** – Choose from various AI image generation models.
* 🧠 **Prompt Recommendations** – Improve prompts with AI-assisted suggestions.
* 📥 **Image Downloading** – Save generated images directly to your device.
* 🎨 **Modern UI/UX** – Responsive and user-friendly design.

---

## 🖼️ How It Works

1. Enter a prompt describing the image you want to create.
2. Optionally add a negative prompt to avoid unwanted content.
3. Select an image generation model.
4. Customize generation settings such as dimensions and sampling parameters.
5. Click **Generate**.
6. Download the generated image.

---

## 🛠️ Tech Stack

### Frontend

* React
* TypeScript
* Tailwind CSS
* TanStack Router
* TanStack Query

### Backend & APIs

* AI Horde API
* Server Functions

### Development Tools

* Vite
* Node.js
* npm

---

## 📂 Project Structure

```text
src/
├── components/
│   ├── ui/
│   └── reusable components
├── lib/
│   ├── horde.functions.ts
│   ├── model-presets.ts
│   └── prompt-inspiration.ts
├── routes/
│   ├── index.tsx
│   └── __root.tsx
├── server.ts
└── start.ts
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/atelier.git
cd atelier
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
AI_HORDE_API_KEY=your_api_key_here
```

### 4. Start the Development Server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5173
```

---

## 🎯 Learning Outcomes

This project provided hands-on experience in:

* Generative AI workflows
* Prompt engineering
* REST API integration
* Modern React development
* TypeScript best practices
* Responsive UI design
* Asynchronous request handling
* Collaborative software development

---

## 🔮 Future Enhancements

* 🔐 User Authentication
* 🖼️ Personal Image Gallery
* 📜 Image Generation History
* 🎭 Image Variations
* 🚀 Image Upscaling
* 🤖 Additional AI Model Integrations
* ☁️ Cloud Deployment
* 📱 Progressive Web App (PWA) Support

---

## 👥 Team

Developed collaboratively by two team members as part of a learning and exploration initiative focused on Generative AI and modern web development.

---

## 📜 License

This project is intended for educational and learning purposes.

---

## ✨ Inspiration

> "Every image begins with an idea. Atelier helps bring it to life."

Whether you're exploring AI creativity, testing prompt ideas, or learning about generative AI systems, Atelier provides an accessible and engaging platform to turn imagination into visuals.

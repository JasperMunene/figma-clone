
## Figma Clone – Real-Time Collaboration App

Hey 👋 I built this real-time collaborative design tool inspired by Figma. The project includes live canvas updates, multi-user collaboration, shape/text editing, and more. It’s powered by modern tech including **Next.js 15**, **React 18**, **TypeScript**, **PostgreSQL**, and **Liveblocks**.

You can sign in, join shared rooms, and design together with others in real time. Everything from setup to deployment is handled within this repo.

### 🔧 Features

* 🔄 Real-time canvas sync across users
* 👀 Live cursor tracking
* 🔗 Room sharing
* 🛠️ Property editor for shapes and text
* 📊 User dashboard
* ✏️ Drawing tools: shapes, freehand, text
* ↩️ Undo / Redo functionality
* 🔀 Layer management (z-index)
* 🔑 Authentication (Sign Up / Sign In)
* 🚀 Deployed on Vercel
* 🗄️ PostgreSQL for database management

---

## Getting Started

Here’s how to get the project up and running locally:

### 1. Clone the Repository

```bash
git clone https://github.com/JasperMunene/figma-clone.git
cd figma-clone
```

### 2. Install Dependencies

Make sure Node.js is installed. Then run:

```bash
npm install
```

### 3. Configure Liveblocks

Sign up at [Liveblocks](https://liveblocks.io/) and create a project. Grab your **public** and **secret** keys.

### 4. Environment Variables

Create a `.env` file in the root directory and fill in the required variables (check `env.js` for the keys you’ll need).

### 5. Start the Dev Server

```bash
npm run dev
```

### 6. Open in Browser

Visit:
[http://localhost:3000](http://localhost:3000)

### Author
Jasper Munene
[devjaspermunene@gmail.com](mailto:devjaspermunene@gmail.com)
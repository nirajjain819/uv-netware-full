# UV Netware - Full Stack Application

**A modern, scalable exam system built with 11ty landing page + React/Vite fullstack application.**

---

## 📋 Project Structure

```
uv-netware-full/
├── frontend/              # 11ty landing page + proxy server
│   ├── _site/            # Static built site
│   ├── server.js         # Express proxy server (port 3000)
│   ├── index.html        # Landing page template
│   └── package.json
│
├── app/                  # React/Vite fullstack system
│   ├── src/             # React components & logic
│   ├── public/          # Static assets
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
└── package.json         # Root scripts for easy management
```

---

## 🚀 Quick Start

### **1. Clone & Install All Dependencies**

```bash
git clone <your-repo-url> uv-netware-full
cd uv-netware-full
npm run install:all
```

### **2. Start Development Servers**

**Option A: Run both in parallel** (recommended)
```bash
npm run dev
```

**Option B: Run separately in different terminals**

Terminal 1 - Frontend (Proxy Server):
```bash
npm run dev:frontend
```

Terminal 2 - App (Vite Dev Server):
```bash
npm run dev:app
```

### **3. Open in Browser**

```
http://localhost:3000          → Landing page
http://localhost:3000/app      → Full app
```

---

## 📚 Available Commands

| Command | Description |
|---------|---|
| `npm run install:all` | Install dependencies in both folders |
| `npm run dev` | Start both servers simultaneously |
| `npm run dev:frontend` | Start proxy server only (port 3000) |
| `npm run dev:app` | Start Vite dev server only (port 5173) |
| `npm run build:frontend` | Build 11ty static site |
| `npm run build` | Build Vite app for production |
| `npm run preview` | Preview production build |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────┐
│      Browser (localhost:3000)       │
└────────────────────┬────────────────┘
                     │
         ┌───────────┴──────────┐
         ▼                      ▼
   /            (root)      /app
    │                         │
    ▼                         ▼
─────────────────────────────────────
│  Express Proxy Server           │  
│  (frontend/server.js)           │  
│  Port: 3000                     │  
│  Serves: _site/index.html       │  
│  Proxies /app → localhost:5173  │  
─────────────────────────────────────
         │                      │
         │              ┌──────▼──────┐
         │              │ Vite Dev    │
         │              │ Server      │
         │              │ Port: 5173  │
         │              │ (app/)      │
         │              └─────────────┘
         │
    ┌────▼─────┐
    │  _site/  │
    │ Static   │
    │ HTML     │
    └──────────┘
```

---

## ⚙️ How It Works

1. **User visits** `localhost:3000`
2. **Express server** (frontend) serves landing page from `_site/index.html`
3. **User clicks** "Get Started"
4. **Browser navigates** to `localhost:3000/app`
5. **Express proxy** redirects request to `localhost:5173` (Vite)
6. **Vite dev server** serves the full React app
7. **Apps runs** seamlessly on single port

---

## 🔧 Proxy Configuration

The proxy is configured in `frontend/server.js`:

```javascript
app.use(
  "/app",
  createProxyMiddleware({
    target: "http://localhost:5173",  // Vite dev server
    changeOrigin: true,
    pathRewrite: {
      "^/app": "",  // Remove /app prefix before forwarding
    },
  })
);
```

---

## 📝 Environment Setup

### Requirements
- **Node.js** v16+ 
- **npm** v8+

### Check Your Environment
```bash
node --version
npm --version
```

---

## 🌐 Deployment to Other Machines

### **Local Network (LAN)**

1. Find your machine's IP:
   ```bash
   ipconfig  # Windows
   ifconfig  # Mac/Linux
   ```

2. Other machines access via:
   ```
   http://YOUR-IP:3000
   http://YOUR-IP:3000/app
   ```

### **Internet Access (ngrok)**

```bash
npm install -g ngrok
ngrok http 3000
```

Access via the generated ngrok URL.

### **Production Deployment**

For 500-1500 users:
- **Frontend**: Deploy to Vercel/Netlify
- **Backend**: Deploy to Railway/AWS/Google Cloud
- **Reverse Proxy**: Use Nginx instead of Node.js

---

## 🛠️ Troubleshooting

### **Port Already in Use**
```bash
# Check what's using port 3000
netstat -ano | findstr :3000  # Windows
lsof -i :3000                 # Mac/Linux

# Kill process on Windows
taskkill /PID <PID> /F
```

### **Proxy Not Working**

1. Ensure both servers are running:
   ```bash
   npm run dev
   ```

2. Check Vite dev server is on port 5173:
   ```bash
   npm run dev:app
   # Look for: "Local: http://localhost:5173/"
   ```

3. Verify `_site/index.html` exists:
   ```bash
   cd frontend
   npx @11ty/eleventy
   ```

### **Module Not Found**

```bash
npm run install:all
```

### **Scripts Not Working in Root**

Make sure you're in project root:
```bash
cd uv-netware-full
npm run dev
```

---

## 📚 Project Details

### **Frontend (Landing Page)**
- **Technology**: 11ty (Static Site Generator)
- **Styling**: CSS Grid + Animations
- **Purpose**: Professional landing page
- **Port**: 3000 (served by Express)

### **App (Fullstack System)**
- **Frontend**: React 19 + Vite
- **Styling**: Tailwind CSS
- **State**: Zustand + Redux
- **Routing**: React Router v7
- **Deployment**: Firebase
- **Port**: 5173 (Vite dev server)

---

## 🤝 Git Workflow

```bash
# Clone with both projects
git clone <repo-url> uv-netware-full

# Install everything
npm run install:all

# Start development
npm run dev

# Make changes in frontend/ or app/
# Commit as usual
git add .
git commit -m "Your changes"
git push
```

---

## 📋 File Overview

**Key Files to Know:**

| File | Purpose |
|------|---------|
| `frontend/server.js` | Express proxy server |
| `frontend/_site/index.html` | Landing page (auto-generated by 11ty) |
| `frontend/index.html` | Landing page source template |
| `app/src/main.jsx` | React app entry point |
| `app/vite.config.js` | Vite configuration |
| `package.json` (root) | Master npm scripts |

---

## 🎯 Next Steps

1. ✅ Install dependencies: `npm run install:all`
2. ✅ Start servers: `npm run dev`
3. ✅ Open browser: `http://localhost:3000`
4. ✅ Click "Get Started" → lands on `/app`
5. ✅ Start building!

---

## 💡 Tips

- **Keep terminals visible** - both servers need to run simultaneously
- **Check console logs** - they'll tell you if something's wrong
- **Hard refresh browser** (Ctrl+Shift+R) if you see stale content
- **Port conflicts?** Change ports in `server.js` and `vite.config.js`

---

## 📞 Support

For issues or questions about the setup, check the troubleshooting section above or review individual project READMEs:
- `frontend/` - 11ty documentation
- `app/` - Vite + React documentation

---

**Happy Building! 🚀**

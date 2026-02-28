#  React App Docker Setup (Node 22 + Nginx)

This guide explains how to containerize a React (Vite) app using Docker with:

* **Node 22** → for building the app
* **Nginx** → for serving the production build

---

# 📦 Prerequisites

Make sure you have installed:

* Docker Desktop

Check:

```bash
docker --version
```

---

# 📁 Step 1 — Create Dockerfile

Create a file named:

```bash
Dockerfile
```

Paste this:

```dockerfile
# Stage 1 - Build
FROM node:22-slim AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build


# Stage 2 - Production
FROM nginx:stable-alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

---

# 🧠 How It Works

### Stage 1 → Build React App

* Uses Node 22
* Installs dependencies
* Runs production build

Output goes to:

```
/app/dist
```

---

### Stage 2 → Serve App

* Uses lightweight Nginx
* Copies built files from Stage 1
* Serves them on port **80**

---

# 🏗️ Step 2 — Build Docker Image

Run inside your project folder:

```bash
docker build -t react-todoapp .
```

---

# ▶️ Step 3 — Run Container

```bash
docker run -p 8030:80 react-todoapp
```

---

# 🌐 Step 4 — Open in Browser

Visit:

```
http://localhost:8030
```

Your React app should now be running inside Docker 🚀

---

# 🛑 Stop Container

Press:

```
CTRL + C
```

OR

```bash
docker ps
docker stop <container-id>
```

---

# 🔄 Rebuild After Changes

Whenever you update your app:

```bash
docker build -t react-todoapp .
docker run -p 8030:80 react-todoapp
```

---

# ☁️ Push to Docker Hub

### Login

```bash
docker login
```

---

### Tag Image

```bash
docker tag react-todoapp <your-username>/react-todoapp
```

---

### Push

```bash
docker push <your-username>/react-todoapp
```

---

# 🚀 Run From Anywhere

Anyone can now run your app using:

```bash
docker run -p 8030:80 <your-username>/react-todoapp
```

---

# 📌 Folder Structure

```
project/
 ├── src/
 ├── public/
 ├── package.json
 ├── Dockerfile
```

---

# 🎯 Outcome

* React app is containerized
* Production ready
* Runs consistently anywhere
* Served using Nginx

---

🐳

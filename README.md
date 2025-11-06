# 🚀 React Application Dockerized with Multi-Stage Build

This project demonstrates how to containerize a React application using a **multi-stage Docker build** process.  
The multi-stage approach helps optimize the final Docker image by separating the **build environment** (Node.js) from the **runtime environment** (Nginx).

---

## 📂 Project Structure

MY-PROJECT/
│
├── public/
│ └── index.html
│
├── src/
│ ├── App.js
│ ├── App.css
│ └── index.js
│
├── package.json
├── Dockerfile
└── .dockerignore


---

## 🎯 Objective

- Build a production-ready React application.
- Create a **multi-stage Dockerfile** that:
  - Uses `node` to **install dependencies and build** the React app.
  - Uses `nginx` to **serve the compiled static files**.
- Reduce final image size by excluding development dependencies.

---

## 🏗 Dockerfile Explanation

This project uses a **2-stage Dockerfile**:

### **Stage 1 – Build the React App**
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

- Installs dependencies
- Builds optimized production files inside `/app/build`

### **Stage 2 – Serve with Nginx**
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

- Copies only the production build files → reduces final image size.
- Serves using Nginx on port `80`.

---

## 🚫 .dockerignore (Important)

node_modules
build
.git
.gitignore
Dockerfile*
npm-debug.log

This keeps unnecessary files out of the Docker build context.

---

## 🏃‍♂️ How to Build and Run the Docker Container

### 1️⃣ Build the Docker image
docker build -t my-react-app .

### 2️⃣ Run the container
docker run -d -p 80:80 my-react-app

### 3️⃣ Open in browser
http://localhost

---

## ✅ Expected Output

When you open the app, you should see:

- React logo spinning
- A message saying:  
  **"🚀 React App Running in Docker! Served via Nginx with a multi-stage Docker build"**

---

## 📦 Final Image Size Advantage

Using multi-stage build ensures:
- Node modules & build tools are **NOT included** in final container
- Final image is small, fast, and deployment-ready

| Build Stage | Purpose | Included in Final Image? |
|------------|---------|--------------------------|
| Node (build) | Install dependencies + build | ❌ No |
| Nginx (runtime) | Serve production build | ✅ Yes |

---

## 🎉 Conclusion

This project demonstrates:
- Efficient React app deployment using Docker
- Clear separation between build/runtime layers
- Significantly reduced final image size

You can now deploy this container to:
- AWS ECS / Elastic Beanstalk
- Azure App Service
- Google Cloud Run
- Kubernetes
- Docker Hub

---

Feel free to **star ⭐ the repository** and improve it further!  
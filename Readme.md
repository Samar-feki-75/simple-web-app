# 🌐 Simple Web App 

This is a simple static website built using **HTML** and **CSS**, packaged into a lightweight **Docker image** using **Nginx**.  
It demonstrates how to containerize and serve a basic web page using Docker.

---

## 🧩 Project Structure

```
simple-web-app/
├── index.html
├── styles.css
└── Dockerfile
```
---

## ⚙️ Run Locally

### 1️⃣ Open directly
Just double-click `index.html` to open it in your browser.

### 2️⃣ Use a local server (optional)
Run in the terminal:
```bash
python3 -m http.server 8080
```
Then visit 👉 http://localhost:8080

## 🐳 Build & Run with Docker
Build the Docker image
```bash

docker build -t simple-web-app .
```
Run the container
```bash
docker run -d -p 8080:80 simple-web-app
```
Then open 👉 http://localhost:8080

## 📦 Dockerfile Explained
```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```
Uses the official Nginx image

Copies the website files to the Nginx web directory

Exposes port 80 for serving the content

## 🧹 Clean Up
List running containers:

```bash
docker ps
```
Stop and remove the container:

```bash
docker stop <container_id>
docker rm <container_id>
```
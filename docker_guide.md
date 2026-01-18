# 🐳 Docker Guide: Running Your First Web Server

## How to Start an Nginx Engine
To run Nginx engine Use this `docker run` command.

### 1. Long Version (Full Flags)

```bash
docker run --detach --publish 8000:80 --name my-webserver nginx

```

### 2. Short Version (Pro Tip)

Professional worker often use short flags:

```bash
docker run -d -p 8000:80 --name my-webserver nginx

```
## Command Breakdown

| Command/Flag | Meaning (Short/Long) | Description |
| --- | --- | --- |
| `docker` | **The Engine** | this command activaes docker software. |
| `run` | **The Action** | It tells to Docker create a new container and start it. |
| `-d` | `--detach` | it means "Run in Background". so terminal will remain free. |
| `-p` | `--publish` | It connects port. This is the format for connecting `Host:Container`. |
| `--name` | `--name` | A unique name for your container (e.g., `webserver`). |
| `nginx` | **Image Name** | The software/image you want to run. |

### Deep Dive into Ports:

1. **System/Host Port (8000):** This is the port on your computer. You would type `localhost:8000` in your browser.
2. **Container Port (80):** This is the port inside the Docker container where Nginx is doing the listings.

---

## Important Concepts

### What is Nginx?

**Nginx** is not a server, but a high-performance **web server** and **reverse proxy**. Its job is to handle requests from the Internet and serve files (images, HTML).

### What is a Container?

**Container** A lightweight package contains all your code and everything necessary to run it (libraries, settings).

> **Easy Setup:** This is a "ready to use" box that you can run on any computer, it will always work the same way because you take your own castle (isolated environment) with you.

### Automatic Image Pulling:

If you don't already have an 'Nginx' image on your computer, Docker will automatically download it from **Docker Hub** (an online cloud) and then run it.

---

* Basically we have two types of port.
    1. **System port** or local host/port eg.8000 or 3000.
    2. **Container port** Nginx default port is 80.



---

## Command Breakdown (Asaan Urdu/Hindi)

| Command/Flag | Meaning (Short/Long) | Description |
| --- | --- | --- |
| `docker` | **The Engine** | this command activaes docker software. |
| `run` | **The Action** | It tells to Docker create a new container and start it. |
| `-d` | `--detach` | it means "Run in Background". so terminal will remain free. |
| `-p` | `--publish` | It connects port. This is the format for connecting `Host:Container`. |
| `--name` | `--name` | A unique name for your container (e.g., `webserver`). |
| `nginx` | **Image Name** | The software/image you want to run. |

### Deep Dive into Ports:

1. **System/Host Port (8000):** This is the port on your computer. You would type `localhost:8000` in your browser.
2. **Container Port (80):** This is the port inside the Docker container where Nginx is doing the listings.

---
# 🐳 Docker Guide: Running Your First Web Server

## How to Start an Nginx Engine

Nginx ko run karne ke liye hum `docker run` command ka istemal karte hain.

### 1. Long Version (Full Flags)

```bash
docker run --detach --publish 8000:80 --name my-webserver nginx

```

### 2. Short Version (Pro Tip)

Professional kaam karte waqt hum aksar short flags use karte hain:

```bash
docker run -d -p 8000:80 --name my-webserver nginx

```

---

## Command Breakdown (Asaan Urdu/Hindi)

| Command/Flag | Meaning (Short/Long) | Description |
| --- | --- | --- |
| `docker` | **The Engine** | Ye main command hai jo Docker software ko activate karti hai. |
| `run` | **The Action** | Ye Docker ko batata hai ke naya container create karo aur usay start karo. |
| `-d` | `--detach` | Iska matlab hai "Background mein chalao". Is se aapka terminal free rehta hai. |
| `-p` | `--publish` | Ye ports ko connect karta hai. Iska format `Host:Container` hota hai. |
| `--name` | `--name` | Aapke container ka ek makhsoos naam (e.g., `webserver`). |
| `nginx` | **Image Name** | Wo software/image jise aap chalana chahte hain. |

### Deep Dive into Ports:

1. **System/Host Port (8000):** Ye aapke computer ka port hai. Aap browser mein `localhost:8000` likhenge.
2. **Container Port (80):** Ye Docker container ke andar ka port hai jahan Nginx listen kar raha hota hai.

---

## Important Concepts

### What is Nginx?

**Nginx** sirf ek server nahi hai, balkay ye ek high-performance **Web Server** aur **Reverse Proxy** hai. Iska kaam internet se aane wali requests ko handle karna aur files (images, HTML) ko serve karna hota hai.

### What is a Container?

**Container** ek halka-phulka (lightweight) package hota hai jis mein aapka saara code aur usay chalane ke liye zaroori cheezan (libraries, settings) maujood hoti hain.

> **Asaan Misal:** Ye ek "Ready-to-use" dibba (box) hai jise aap kisi bhi computer par chalayein, ye hamesha ek hi tarah se kaam karega kyunke ye apne sath apna mahool (Isolated Environment) lekar chalta hai.

### Automatic Image Pulling:

Agar aapke computer mein `nginx` ki image pehle se nahi hai, to Docker khud ba khud usay **Docker Hub** (online cloud) se download (pull) karega aur phir run karega.

---

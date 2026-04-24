# Assignment: Introduction to Docker
## Worth: 60 Points

## Overview

Docker is the industry-standard tool for packaging and running software in isolated, reproducible environments called **containers**. Instead of installing software directly on your machine — where it can conflict with other software, behave differently on different operating systems, or be hard to share with others — Docker lets you bundle an entire application and all its dependencies into a single portable unit.

Think of a container like a shipping container: the contents are standardized and self-contained, so they can be shipped anywhere and opened identically, whether on a cargo ship, a truck, or a warehouse loading dock. Docker containers work the same way — you can run them on your laptop, a coworker's machine, or a cloud server, and they behave identically.

In this assignment you will read the official Docker documentation, follow hands-on examples, and answer conceptual questions to build a foundation for the PostGIS and GeoServer assignments that follow in Modules 5 and 6.

## Prerequisites

- Docker Desktop installed on your computer
  - **Windows:** [docs.docker.com/desktop/install/windows-install/](https://docs.docker.com/desktop/install/windows-install/) — requires WSL2 (Windows Subsystem for Linux 2)
  - **Mac:** [docs.docker.com/desktop/install/mac-install/](https://docs.docker.com/desktop/install/mac-install/)
  - **Linux:** [docs.docker.com/desktop/install/linux-install/](https://docs.docker.com/desktop/install/linux-install/)
- A free Docker Hub account: [hub.docker.com/signup](https://hub.docker.com/signup)

## Reading & Tutorial

### Background Video
Watch this 8-minute overview of Docker concepts before starting the documentation:
[youtube.com/watch?v=YFl2mCHdv24](https://www.youtube.com/watch?v=YFl2mCHdv24)

### Background Article
Read: [docker.com/resources/what-container](https://www.docker.com/resources/what-container)

### Official Docker "Get Started" Tutorial
Work through the following pages of the official Docker documentation. Follow the examples on your own computer — you will need to complete them to answer the questions and capture the required screenshots.

| Section | URL |
|---------|-----|
| Part 1 — Orientation and Setup | [docs.docker.com/get-started/introduction/get-docker-desktop/](https://docs.docker.com/get-started/introduction/get-docker-desktop/) |
| Part 2 — Containerize an Application | [docs.docker.com/get-started/introduction/build-and-push-first-image/](https://docs.docker.com/get-started/introduction/build-and-push-first-image/) |
| Volumes Overview | [docs.docker.com/storage/volumes/](https://docs.docker.com/storage/volumes/) |

> **Port note:** The current Docker "Get Started" tutorial uses port **8080** (e.g., `docker run -p 8080:8080 ...`). Older versions of the tutorial used port 4000. If your terminal commands reference port 4000, update them to 8080.

## Deliverables

Submit a Pull Request from a branch named `solution` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `answers.txt` | 40 pts (4 pts each) | Answers to the 10 short-answer questions below |
| `screencap-volume-inspect.png` | 10 pts | Screenshot of `docker volume inspect my-vol` output |
| Pull Request | 10 pts | PR from `solution` → `master`, not merged |

---

## Assignment

### Part 1 — Short Answer Questions

Create a plain text file named `answers.txt` and write your answers to the following questions. Number each answer clearly.

**(4 points each)**

1. What is your Docker Hub username? Your instructor will run:
   ```
   docker run -p 8080:8080 your_username/getting-started
   ```
   This verifies your image has been published to Docker Hub. Confirm you have tagged and pushed it before submitting.

2. What is Docker?

3. What is a Docker container?

4. What is a Docker image?

5. What is a Docker volume?

6. What is port-forwarding (port mapping)? In `docker run -p 8080:8080`, which port is on your computer and which is inside the container?

7. What is a Docker tag?

8. What is a Docker layer?

9. What is the difference between a Docker tag and a Docker image ID?

10. What is the difference between Docker Hub, a Docker repository, and a Docker image?

### Part 2 — Volume Inspect Screenshot

While working through the Volumes documentation, follow the steps in the **Create and manage volumes** section to create a volume named `my-vol`.

Run the following command in your terminal:
```
docker volume inspect my-vol
```

Take a screenshot showing the terminal output. Name it `screencap-volume-inspect.png` and add it to your `solution` branch.

### Part 3 — Publish Your Image to Docker Hub

After completing Part 2 of the "Get Started" tutorial, you should have:
1. Built a Docker image tagged with your Docker Hub username
2. Pushed it to your Docker Hub repository

Confirm you can see your image at `hub.docker.com/u/your_username` before submitting.

---

## Submission

1. Add `answers.txt` and `screencap-volume-inspect.png` to a branch named `solution`
2. Commit: `Add Docker intro answers and volume inspect screenshot`
3. Push and open a Pull Request from `solution` → `master`
4. Do NOT merge — leave the PR open for instructor review

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Docker Desktop won't start on Windows | Make sure WSL2 is installed and enabled. Run `wsl --install` in PowerShell as administrator, then restart |
| `docker: command not found` | Docker Desktop must be running (check the system tray). Restart your terminal after installing |
| Port 8080 already in use | Stop whatever is using port 8080, or change the host port: `docker run -p 9090:8080 ...` |
| Can't push to Docker Hub | Make sure you ran `docker login` and are using the correct username in your image tag |
| `docker volume inspect` returns empty | Make sure you created the volume first with `docker volume create my-vol` |

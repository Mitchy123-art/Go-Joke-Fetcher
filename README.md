# Go Joke Fetcher – Capstone Toolkit
A beginner-friendly Go program that fetches 3 random jokes concurrently using goroutines and channels.

## 1. Title & Objective
**Technology Chosen:** Go (Golang)  
**Why I chose it:** Clean syntax, excellent built-in concurrency, and it’s not Python/Java/JavaScript.  
**End Goal:** Help any beginner install Go and run a fun concurrent joke fetcher.

## 2. Quick Summary of the Technology
Go is a fast, modern language created by Google. It has built-in concurrency (goroutines) and is used for tools like Docker and Kubernetes.

## 3. System Requirements
- Windows, macOS, or Linux  
- Go 1.21+  
- Any code editor (VS Code recommended)  
- Internet connection

No external packages needed.

## 4. Installation & Setup
```bash
# 1. Install Go → https://go.dev/dl/
# 2. Verify
go version

# 3. Create project
mkdir joke-fetcher && cd joke-fetcher
go mod init joke-fetcher

# 4. Add main.go (code below) and run
go run main.go

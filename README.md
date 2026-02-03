# HTTP Server Built on TCP (Go)

This project demonstrates how to build a **basic HTTP server from scratch using raw TCP** in Go, without using `net/http` or any framework.

The goal is to understand **how HTTP actually works under the hood**.

---

## Why This Project Exists

Most Go developers start with `net/http` or frameworks like Gin or Echo.  
This project helps you understand:

- HTTP is **just text over TCP**
- How browsers talk to servers
- What frameworks abstract away
- How routing, middleware, and handlers really work

If you understand this project, `net/http` will feel obvious instead of magical.

---

## How HTTP Works (Very Brief)

1. Client opens a TCP connection
2. Client sends a text-based HTTP request
3. Server reads and parses the request
4. Server writes a text-based HTTP response
5. Connection is closed

This project implements exactly that.

---

# Day-18-100-Days-challenge-in-cybersecurity-
# Day 18: Burp Suite Fundamentals - Interception & Manipulation

**Date:** January 14, 2026
**Topic:** Web Application Security / Tooling

## 📝 Overview
On Day 18, I focused on setting up and utilizing **Burp Suite** to perform Man-in-the-Middle (MITM) analysis on web traffic. The core objective was to understand how HTTP requests can be captured, analyzed, and altered in transit to test application logic.

## 🛠️ Tools Used
* **Burp Suite (Community Edition):** Proxy and Repeater tools.
* **FoxyProxy / Browser Proxy Settings:** Configuring traffic routing to 127.0.0.1:8080.
* **Test Environment:** [Insert your target environment here, e.g., DVWA / Juice Shop / PortSwigger Labs]

## 🔑 Key Concepts Learned

### 1. Interception (The Proxy)
* **Concept:** Acting as a checkpoint between the client (browser) and the server.
* **Action:** configured the proxy listener to pause HTTP requests, allowing for inspection of headers, cookies, and payload data before the server processes them.

### 2. Modification (Parameter Tampering)
* **Concept:** Altering data in transit to bypass client-side restrictions or test business logic.
* **Practical:**
    * Intercepted a POST request.
    * Modified parameters (e.g., `price=100` to `price=1` or `isAdmin=false` to `isAdmin=true`).
    * Forwarded the manipulated request to observe server behavior.

### 3. Replay (The Repeater)
* **Concept:** A workflow for efficient manual testing.
* **Action:** Sent intercepted requests to the **Repeater** tab to modify and resend them multiple times. This allows for rapid fuzzing of inputs without reloading the web page.

## 🧪 Lab Notes
* Successfully intercepted login credentials in plain text (HTTP).
* Modified a request to bypass a simple length restriction on a form field.

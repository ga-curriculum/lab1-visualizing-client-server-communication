## Lab: Visualizing Client–Server Communication

## Learning Objectives

By the end of this lab, students will be able to:

1. Explain the roles of the **client** and **server** in a web application
2. Diagram a basic **HTTP request–response cycle**
3. Create a **minimal HTTP server** using Node.js
4. Send a request to the server and interpret the response

---

## Prerequisites

Students should already be familiar with:

* Basic JavaScript syntax
* Running JavaScript with Node.js
* Using the terminal/command line

---

## Part 1: Conceptual Understanding – Client–Server Diagram

### Step 1: Review the Client–Server Model

Briefly review or read:

* **Client**: Initiates requests (browser, curl, Postman)
* **Server**: Listens for requests and sends responses
* **HTTP**: The protocol that defines how requests and responses are structured

---

### Step 2: Diagram the Interaction

Create a diagram (on paper, whiteboard, or digital tool) that shows:

**Required elements:**

* Client (Browser)
* Server (Node.js)
* HTTP Request

  * Method (GET)
  * URL (e.g., `/`)
* HTTP Response

  * Status code (200)
  * Body (text message)

**Example flow (textual):**

```
Browser
   |
   |  GET /
   |
Node.js Server
   |
   |  200 OK
   |  "Hello from the server!"
   |
Browser
```

📌 **Deliverable:**
A labeled diagram showing request → response flow

---

## Part 2: Hands-On – Building a Minimal HTTP Server

### Step 3: Project Setup

1. Create a new folder:

   ```bash
   mkdir simple-server
   cd simple-server
   ```

2. Create a JavaScript file:

   ```bash
   touch server.js
   ```

---

### Step 4: Create the HTTP Server (15 min)

Open `server.js` and add the following code:

```js
const http = require('http');

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello from the server!');
});

const PORT = 3000;

server.listen(PORT, () => {
  console.log(`Server running at http://localhost:${PORT}`);
});
```

---

### Step 5: Run and Test the Server

1. Start the server:

   ```bash
   node server.js
   ```

2. Test it in **one** of the following ways:

   * Open a browser and visit:
     `http://localhost:3000`
   * OR use curl:

     ```bash
     curl http://localhost:3000
     ```

✅ You should see:
`Hello from the server!`

---

### Step 6: Connect Code to the Diagram

Answer the following questions:

* Which part of the code handles the **request**?
* Where is the **response body** defined?
* What happens when the browser refreshes the page?

📌 **Deliverable:**
Short written answers (2–3 sentences each)

---

## Stretch (Optional, if time allows)

* Change the response message
* Log the request method and URL:

  ```js
  console.log(req.method, req.url);
  ```
* Change the port number and test again

---

## Final Deliverables Checklist

Students should submit:

* ✅ Client–server interaction diagram
* ✅ `server.js` file
* ✅ Screenshot or confirmation of server response
* ✅ Written reflection questions

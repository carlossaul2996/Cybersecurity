# Client-Server Basics

Section: Computer Fundamentals · TryHackMe Pre Security

- **What I learned:** Early computers worked alone. Once networks connected them, computers started to specialize: some offer services (servers) and others use them (clients). The room explains this with a pizza takeaway:
  - **Client:** the customer who wants something, like a browser. The client always starts the conversation.
  - **Server:** the pizza shop that provides the service, like a web server sending back a page.
  - **Request and response:** the order is the request and the pizza is the response. If the order is badly formatted or the item is not available, the server sends back an error response.
  - **Protocol:** the shared rules both sides follow: which commands exist, how a request is structured, what syntax is used, and what response comes back, even for a faulty request.
  - **Port:** the door for one specific service. One server can run several services at the same time, each on its own port, like separate doors for takeaway, dine-in and delivery.
  - **DNS:** works like a GPS. It turns a name, such as a website address, into an IP address, the server's location.
  - **HTTP(S):** the protocol of the web. It is stateless, meaning every request is handled on its own. Websites remember a logged-in user with a session identifier, often stored in a cookie or token, that is sent with every request.
  - **HTTP methods:** HTTP has 9 core methods (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS, CONNECT, TRACE). GET retrieves a resource, such as a web page.
  - **Parts of a URL:** the scheme is the protocol before `://` (http or https), the host is the name right after it, and the filename or path comes after the next `/`.
  - **Response:** the server answers with a status code (200 OK means success), a header with metadata, and a body with the content itself.
- **Tool:** Firefox Developer Tools (F12 → Network tab), to see every request a page makes and check its scheme, host, filename, IP address and status.
- **Real-world use:** When a website fails to load or a login stops working, a developer or security analyst opens the Network tab to see which requests failed, what status codes came back, and which hosts the page is contacting. A request to an unknown host can be a sign that something is wrong.
- **Open question:** If the server only recognizes a logged-in user by the session cookie sent with each request, what happens if an attacker steals that cookie?
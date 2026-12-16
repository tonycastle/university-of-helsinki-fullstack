sequenceDiagram
actor User
participant Browser
participant Server

    User->>Browser: Open /exampleapp/spa
    Browser->>Server: GET /exampleapp/spa
    Server-->>Browser: HTML document

    Browser->>Server: GET /exampleapp/main.css
    Server-->>Browser: CSS stylesheet

    Browser->>Server: GET /exampleapp/spa.js
    Server-->>Browser: JavaScript code

    Note over Browser: Execute spa.js, register the form handler,<br/>and request the existing notes.

    Browser->>Server: GET /exampleapp/data.json
    Server-->>Browser: JSON containing the notes

    Note over Browser: Run the callback, store the notes locally,<br/>and render them using the DOM.
    Browser-->>User: Display the notes and the form

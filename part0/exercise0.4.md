sequenceDiagram
actor User
participant Browser
participant Server

    User->>Browser: Enter a note and click Save
    Browser->>Server: POST /exampleapp/new_note<br/>Form body: note=Hello
    Note right of Server: Create the note with a timestamp<br/>and add it to the in-memory array.
    Server-->>Browser: 302 Found<br/>Location: /exampleapp/notes

    Browser->>Server: GET /exampleapp/notes
    Server-->>Browser: HTML document

    Browser->>Server: GET /exampleapp/main.css
    Server-->>Browser: CSS stylesheet

    Browser->>Server: GET /exampleapp/main.js
    Server-->>Browser: JavaScript code

    Note over Browser: Execute main.js to fetch the notes.

    Browser->>Server: GET /exampleapp/data.json
    Server-->>Browser: JSON containing the updated notes

    Note over Browser: Run the callback and update the DOM.
    Browser-->>User: Display the updated notes list

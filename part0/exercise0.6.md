sequenceDiagram
actor User
participant Browser
participant Server

    User->>Browser: Enter a note and click Save

    Note over Browser: Call preventDefault() to stop<br/>normal form submission.
    Browser->>Browser: Create a note with content and timestamp
    Browser->>Browser: Add the note to the local notes array
    Browser->>Browser: Clear the input and redraw the notes list

    Browser->>Server: POST /exampleapp/new_note_spa<br/>Content-Type: application/json<br/>Body: JSON containing content and date
    Note right of Server: Add the note to the in-memory array.
    Server-->>Browser: 201 Created

    Note over Browser: No redirect or page reload.<br/>The updated notes are already displayed.

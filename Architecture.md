- Frontend
  - Store (state tree, can be synced with backend)
    - Channels
      - Channel (can be synced with different backends, or local-only [local storage or ephermeral, history limit or no])
        - Messages
        - Collections (can be a full collection or just a link to a collection)
        - Commands
        - Completion/Input engine
        - Output/Display engine
  - App commands, such as creating, joining, and switching between channels

Installing: simply build or release and deploy to a static host, and use the interface to create a backend and log into it
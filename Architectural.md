// Clean Separation of Concerns Pattern (Agri-Trade Bot)

Receive Telegram Webhook Update
└── app.py (Entry Point)
    ├── Validates secret token & passes JSON to message handler
    │
    └── src/handlers/message_handler.py (Router)
        │
        ├── [Command: /weather]
        │   ├── Pass request to network service
        │   ├── src/services/weather_service.py 
        │   │   ├── Makes HTTP call to wttr.in API safely
        │   │   └── Returns precise weather dictionary (temp, humidity, etc.)
        │   └── Router formats raw values and sends text message to user
        │
        └── [Command: /view_catalog]
            ├── Pass request to database service
            ├── src/services/catalog_service.py
            │   ├── Executes SQL query securely
            │   └── Returns list of crop objects
            └── Router formats crop data into Inline Keyboard and sends to user
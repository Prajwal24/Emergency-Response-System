                        +------------------------+
                        |    Citizen Mobile App  |
                        +------------------------+
                                   |
                                   |
                              HTTPS/WebSocket
                                   |
                                   |
                        +------------------------+
                        |     FastAPI Backend    |
                        +------------------------+
           /               |                |              \
          /                |                |               \
         /                 |                |                \
 PostgreSQL          Firebase FCM      Google Maps       Redis Cache
(Database)         (Notifications)      (Routes)      (Live Locations)
         \
          \
           +-------------------------+
           | Driver Mobile App       |
           +-------------------------+
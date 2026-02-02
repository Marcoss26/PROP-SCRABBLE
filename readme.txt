Scrabble Game Management System

University project implementing a Scrabble game developed in Java. The project follows a three-layer architecture pattern comprising:

- Persistence Layer: For data storage and retrieval 
- Domain Layer: for game logic (game rules, scoring, AI, ranking)
- Presentation Layer: With an interactive GUI using Java Swing

The system enables users to play Scrabble games, manage profiles, view rankings, and persist all relevant data.



Features

Game Management

- Create new games with customizable settings (board size, dictionary, players)
- Play games against human or AI opponents
- Save and load ongoing games
- Automatic scoring and validation of moves

Profile Management

- Create and manage user profiles
- Track games played, games won, win rate, and score statistics

Ranking System

- View global rankings based on wins and performance
- Rankings respect profile privacy settings

Dictionary Management

- Manage multiple dictionaries (Spanish, English, Catalan)
- Validate words during gameplay

User Interface

- GUI built with Java Swing
- Interactive board and rack for tile placement
- Dialogs for game actions, errors, and confirmations

Technical Details

- Built with: Java 17+
- GUI: Java Swing
- Architecture: Three-layer (Persistence, Domain, Presentation)
- Data Persistence: JSON files (using json-simple)
- Build System: Makefile 

Building and Running

To build the project different commands are required depending OS:

 - Windows: make run-Presentation-Windows
 - Linux and Mac: make run-Presentation-LinMac 

```mermaid
flowchart TB
    %% Main Components
    App[WearablesApp<br/>Mobile Application]
    B2C[Azure AD B2C<br/>Authentication Service]
    BlobStorage[Azure Blob Storage<br/>azureml-blobstore]
    TableStorage[Azure Table Storage<br/>Patient & Sensor Data]
    
    %% Azure Functions
    UploadFunc[Azure Function<br/>UploadSensorDataFunction<br/>POST /api/sensor-data]
    UnzipFunc[Azure Function<br/>UnzipSensorDataFunction<br/>Blob Trigger]
    ProcessFunc[Azure Function<br/>ProcessSensorDataFunction<br/>Direct Invocation]
    MLFunc[Azure Function<br/>TriggerAzureMlFunction<br/>Direct Invocation]
    GetDataFunc[Azure Function<br/>GetPatientSensorDataFunction<br/>GET /api/patients/{id}/data]
    
    %% External AI Service
    AzureML[Azure ML Endpoint<br/>AI Analysis Service<br/>wearables-infer.germanywestcentral]
    
    %% Authentication Flow
    App -->|1. Authenticate User| B2C
    B2C -->|2. JWT Token| App
    
    %% Upload Flow
    App -->|3. Upload Sensor Data<br/>ZIP/TXT File + Token| UploadFunc
    UploadFunc -->|4. Store in temp folder| BlobStorage
    BlobStorage -->|5. Blob Created Event| UnzipFunc
    UnzipFunc -->|6. Extract TXT from ZIP| BlobStorage
    UnzipFunc -->|7. Direct Call| ProcessFunc
    
    %% Processing Flow
    ProcessFunc -->|8. Download TXT File| BlobStorage
    ProcessFunc -->|9. Parse & Calculate<br/>SpO2, Respiratory Rate| ProcessFunc
    ProcessFunc -->|10. Store Processed Data| TableStorage
    ProcessFunc -->|11. Direct Call| MLFunc
    
    %% AI Analysis Flow
    MLFunc -->|12. Upload to ML Storage| BlobStorage
    MLFunc -->|13. HTTP POST<br/>subject_id + timestamp| AzureML
    AzureML -->|14. AI Analysis Results<br/>JSON Response| MLFunc
    MLFunc -->|15. Return Results| ProcessFunc
    
    %% Retrieval Flow
    App -->|16. Request Data<br/>GET + Token| GetDataFunc
    GetDataFunc -->|17. Query Patient Data| TableStorage
    TableStorage -->|18. Sensor Data + Alerts| GetDataFunc
    GetDataFunc -->|19. JSON Response<br/>Graphs, Averages, Alerts| App
    
    %% Styling
    classDef appStyle fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    classDef authStyle fill:#E94B3C,stroke:#A63428,stroke-width:2px,color:#fff
    classDef storageStyle fill:#00A4EF,stroke:#007ACC,stroke-width:2px,color:#fff
    classDef functionStyle fill:#68217A,stroke:#4A1A5C,stroke-width:2px,color:#fff
    classDef aiStyle fill:#F25022,stroke:#C73F1A,stroke-width:2px,color:#fff
    
    class App appStyle
    class B2C authStyle
    class BlobStorage,TableStorage storageStyle
    class UploadFunc,UnzipFunc,ProcessFunc,MLFunc,GetDataFunc functionStyle
    class AzureML aiStyle
```


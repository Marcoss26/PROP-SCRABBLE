```mermaid
flowchart TB
    %% Application Layer
    App(["WearablesApp<br/>Mobile Application"])
    
    %% Authentication
    B2C["Azure AD B2C<br/>Identity & Access Management"]
    
    %% Azure Resource Group
    subgraph Azure["Azure Cloud Platform"]
        direction TB
        
        subgraph Compute["Compute Services"]
            Functions{{"Azure Functions<br/>Serverless Compute<br/>HTTP & Blob Triggers"}}
        end
        
        subgraph Storage["Storage Services"]
            BlobStorage[("Azure Blob Storage<br/>azureml-blobstore<br/>Sensor Files")]
            TableStorage[("Azure Table Storage<br/>Patient & Sensor Data")]
        end
        
        subgraph AI["AI & Analytics"]
            AzureML["Azure Machine Learning<br/>Inference Endpoint<br/>wearables-infer"]
        end
        
        subgraph Monitoring["Monitoring & Observability"]
            AppInsights["Application Insights<br/>Telemetry & Logging"]
        end
    end
    
    %% Connections
    App <-->|"OAuth 2.0 / JWT Tokens"| B2C
    App <-->|"HTTPS REST API"| Functions
    
    Functions <-->|"Read/Write Binary Files"| BlobStorage
    Functions <-->|"CRUD Operations"| TableStorage
    
    Functions -->|"Inference Request"| AzureML
    AzureML -->|"Prediction Results"| Functions
    
    Functions -.->|"Telemetry & Logs"| AppInsights
    App -.->|"Client Telemetry"| AppInsights
    
    BlobStorage -.->|"Event Grid Blob Created"| Functions
    
    %% Styling
    classDef appStyle fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    classDef authStyle fill:#E94B3C,stroke:#A63428,stroke-width:3px,color:#fff
    classDef computeStyle fill:#68217A,stroke:#4A1A5C,stroke-width:3px,color:#fff
    classDef storageStyle fill:#00A4EF,stroke:#007ACC,stroke-width:3px,color:#fff
    classDef aiStyle fill:#F25022,stroke:#C73F1A,stroke-width:3px,color:#fff
    classDef monitorStyle fill:#7FBA00,stroke:#5C8700,stroke-width:3px,color:#fff
    classDef groupStyle fill:#f0f0f0,stroke:#666,stroke-width:2px,color:#333
    
    class App appStyle
    class B2C authStyle
    class Functions computeStyle
    class BlobStorage,TableStorage storageStyle
    class AzureML aiStyle
    class AppInsights monitorStyle
    class Compute,Storage,AI,Monitoring groupStyle
```

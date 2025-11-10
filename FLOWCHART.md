# System Architecture Flowchart

```mermaid
flowchart TB
    subgraph Client["📱 Android Application"]
        Farmer["Farmer User"]
        Features["• Disease Detection<br>• AI Chat (Text/Voice)<br>• Weather Forecast<br>• Market Prices<br>• Farm Management<br>• Community Feed"]
    end
    
    subgraph Backend["⚙️ FastAPI Backend Server"]
        ImageDetection["Image Detection API"]
        ChatBot["Chat & Voice API"]
        DataAPIs["Data APIs<br>(Weather/Market/Crops/Posts)"]
    end
    
    subgraph AI["🤖 AI/ML Services"]
        Roboflow["Roboflow<br>Disease Detection"]
        Gemini["Google Gemini<br>AI Assistant"]
        Deepgram["Deepgram<br>Speech-to-Text"]
    end
    
    subgraph External["🌐 External APIs"]
        WeatherAPI["Weather API"]
        MarketAPI["Gov Market Data"]
    end
    
    subgraph Storage["💾 Data Storage"]
        DB[("Supabase<br>PostgreSQL + Storage")]
        Cache[("Redis<br>Chat History")]
        FCM["Firebase<br>Push Notifications"]
    end
    
    %% Main flows
    Farmer -->|Interacts| Features
    Features <-->|REST API| Backend
    
    ImageDetection -->|Analyze Image| Roboflow
    ImageDetection -->|Generate Advice| Gemini
    ImageDetection -->|Store| DB
    
    ChatBot -->|Convert Speech| Deepgram
    ChatBot -->|AI Response| Gemini
    ChatBot <-->|History| Cache
    ChatBot -->|Store Files| DB
    
    DataAPIs -->|Fetch Weather| WeatherAPI
    DataAPIs -->|Fetch Prices| MarketAPI
    DataAPIs -->|Translate| Gemini
    DataAPIs <-->|CRUD Operations| DB
    DataAPIs -->|Send Alerts| FCM
    
    FCM -.->|Push Notifications| Client
    
    %% Styling
    classDef clientClass fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    classDef backendClass fill:#fff3e0,stroke:#e65100,stroke-width:3px
    classDef aiClass fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    classDef externalClass fill:#fce4ec,stroke:#c2185b,stroke-width:3px
    classDef storageClass fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
    
    class Client,Farmer,Features clientClass
    class Backend,ImageDetection,ChatBot,DataAPIs backendClass
    class AI,Roboflow,Gemini,Deepgram aiClass
    class External,WeatherAPI,MarketAPI externalClass
    class Storage,DB,Cache,FCM storageClass
```

## System Overview

### Architecture Layers

**1. Client Layer (Android App)**
- User interface for farmers
- Core features: Disease detection, AI chat, weather, market data, farm management, community

**2. Backend Layer (FastAPI)**
- **Image Detection API**: Handles crop image uploads and disease analysis
- **Chat & Voice API**: Manages text/voice conversations with AI assistant
- **Data APIs**: Provides weather, market prices, CRUD operations for farms/crops/posts

**3. AI/ML Services**
- **Roboflow**: Detects plant diseases and pests from images
- **Google Gemini**: AI assistant for chat, analysis generation, translation, TTS
- **Deepgram**: Converts speech to text

**4. External Data Sources**
- **Weather API**: 5-day forecast data
- **Government Market API**: Real-time commodity prices

**5. Data Storage**
- **Supabase**: PostgreSQL database + file storage (images, audio)
- **Redis**: Chat history caching for fast retrieval
- **Firebase**: Push notifications for weather alerts

### Key Flows

1. **Disease Detection**: Upload image → Roboflow detects → Gemini generates treatment advice
2. **AI Chat**: User message → Gemini responds → History stored in Redis
3. **Voice Chat**: Audio → Deepgram transcribes → Gemini responds → TTS output
4. **Weather & Alerts**: Fetch weather → Store in DB → Push notifications via Firebase
5. **Market Data**: Query government API → Translate if needed → Return to app

### Technology Stack

- **Backend**: FastAPI (Python)
- **AI/ML**: Roboflow, Google Gemini AI, Deepgram
- **Database**: Supabase (PostgreSQL)
- **Cache**: Redis
- **Notifications**: Firebase Cloud Messaging
- **Frontend**: Android Application

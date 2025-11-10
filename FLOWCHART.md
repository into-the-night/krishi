# System Architecture Flowchart

```mermaid
flowchart TB
    subgraph Users["👥 Users"]
        Farmer["🌾 Farmer"]
        Admin["👤 Admin"]
    end
    
    subgraph AndroidApp["📱 Android Application"]
        ImageUpload["Upload Crop Image"]
        ChatInterface["AI Chat Assistant"]
        VoiceChat["Voice Input/Output"]
        WeatherView["Weather Dashboard"]
        MarketView["Market Prices"]
        CropManagement["Crop/Farm Management"]
        CommunityFeed["Community Posts & Feed"]
    end
    
    subgraph Backend["🖥️ FastAPI Backend Server"]
        direction TB
        ImageDetectionAPI["/image_detection/detect"]
        ChatAPI["/chat/message<br>/chat/voice<br>/chat/tts"]
        WeatherAPI["/weather/get"]
        MarketAPI["/market/get"]
        CropAPI["/crops/create<br>/crops/get"]
        FarmerAPI["/farmer/create<br>/farmer/update"]
        PostsAPI["/posts/create<br>/posts/feed<br>/posts/like"]
        CommentsAPI["/comments/create<br>/comments/get"]
    end
    
    subgraph AIModels["🤖 AI & ML Services"]
        RoboflowModel["Roboflow Workflow<br>Plant Disease & Pest Detection"]
        GeminiAI["Google Gemini AI<br>- Analysis Generation<br>- Chat Responses<br>- Text-to-Speech<br>- Translation"]
        DeepgramSTT["Deepgram<br>Speech-to-Text"]
    end
    
    subgraph ExternalAPIs["🌐 External Data APIs"]
        WeatherAPIExt["Weather API<br>5-Day Forecast"]
        MarketAPIExt["Government of India<br>Market Data API"]
    end
    
    subgraph DataLayer["💾 Data & Storage Layer"]
        Supabase[("Supabase<br>PostgreSQL Database<br>+ File Storage")]
        Redis[("Redis<br>Chat History<br>Session Management")]
        Firebase["Firebase Cloud<br>Push Notifications<br>Topic Subscriptions"]
    end
    
    %% Flow 1: Image Detection & Disease Analysis
    Farmer -->|"1. Upload Crop Image"| ImageUpload
    ImageUpload -->|"POST /image_detection/detect"| ImageDetectionAPI
    ImageDetectionAPI -->|"Send Image"| RoboflowModel
    RoboflowModel -->|"Disease & Pest Predictions"| ImageDetectionAPI
    ImageDetectionAPI -->|"Request Analysis"| GeminiAI
    GeminiAI -->|"Generate Diagnosis<br>& Treatment Recommendations"| ImageDetectionAPI
    ImageDetectionAPI -->|"Save Image"| Supabase
    ImageDetectionAPI -->|"Store Chat Context"| Redis
    ImageDetectionAPI -->|"Return Analysis"| ImageUpload
    ImageUpload -->|"Display Results"| Farmer
    
    %% Flow 2: AI Chat Assistant
    Farmer -->|"2. Ask Question"| ChatInterface
    ChatInterface -->|"POST /chat/message"| ChatAPI
    ChatAPI -->|"Get History"| Redis
    Redis -->|"Recent Messages"| ChatAPI
    ChatAPI -->|"Generate Response"| GeminiAI
    GeminiAI -->|"AI Reply"| ChatAPI
    ChatAPI -->|"Save Message"| Redis
    ChatAPI -->|"Return Response"| ChatInterface
    ChatInterface -->|"Display Answer"| Farmer
    
    %% Flow 3: Voice Chat
    Farmer -->|"3. Voice Input"| VoiceChat
    VoiceChat -->|"POST /chat/voice"| ChatAPI
    ChatAPI -->|"Convert Audio"| DeepgramSTT
    DeepgramSTT -->|"Text Query"| ChatAPI
    ChatAPI -->|"Get AI Response"| GeminiAI
    ChatAPI -->|"Text-to-Speech"| GeminiAI
    GeminiAI -->|"Audio Reply"| ChatAPI
    ChatAPI -->|"Save to Storage"| Supabase
    ChatAPI -->|"Return Audio URL"| VoiceChat
    
    %% Flow 4: Weather Monitoring
    Farmer -->|"4. View Weather"| WeatherView
    WeatherView -->|"GET /weather/get"| WeatherAPI
    WeatherAPI -->|"Get Farm Locations"| Supabase
    Supabase -->|"Farm Districts/States"| WeatherAPI
    WeatherAPI -->|"Request Forecast"| WeatherAPIExt
    WeatherAPIExt -->|"5-Day Weather Data"| WeatherAPI
    WeatherAPI -->|"Translate if needed"| GeminiAI
    GeminiAI -->|"Localized Data"| WeatherAPI
    WeatherAPI -->|"Return Weather Info"| WeatherView
    WeatherAPI -->|"Weather Alerts"| Firebase
    Firebase -->|"Push Notifications"| AndroidApp
    
    %% Flow 5: Market Prices
    Farmer -->|"5. Check Prices"| MarketView
    MarketView -->|"POST /market/get"| MarketAPI
    MarketAPI -->|"Query by Filters"| MarketAPIExt
    MarketAPIExt -->|"Commodity Prices"| MarketAPI
    MarketAPI -->|"Translate"| GeminiAI
    GeminiAI -->|"Localized Data"| MarketAPI
    MarketAPI -->|"Return Market Data"| MarketView
    
    %% Flow 6: Crop & Farm Management
    Farmer -->|"6. Register Farm/Crop"| CropManagement
    CropManagement -->|"POST /farmer/create"| FarmerAPI
    FarmerAPI -->|"Create Farmer Profile"| Supabase
    CropManagement -->|"POST /crops/create"| CropAPI
    CropAPI -->|"Create Farm & Crop"| Supabase
    CropAPI -->|"Subscribe to Weather Alerts"| Firebase
    Supabase -->|"Confirmation"| CropManagement
    
    %% Flow 7: Community Features
    Farmer -->|"7. Create Post"| CommunityFeed
    CommunityFeed -->|"POST /posts/create"| PostsAPI
    PostsAPI -->|"Save Post"| Supabase
    CommunityFeed -->|"GET /posts/feed"| PostsAPI
    PostsAPI -->|"Fetch Posts"| Supabase
    PostsAPI -->|"Translate Content"| GeminiAI
    Supabase -->|"Posts Data"| PostsAPI
    PostsAPI -->|"Return Feed"| CommunityFeed
    
    CommunityFeed -->|"Add Comment"| CommentsAPI
    CommentsAPI -->|"Store Comment"| Supabase
    CommunityFeed -->|"Like/Dislike"| PostsAPI
    PostsAPI -->|"Update Counts"| Supabase
    
    %% Admin Management
    Admin -->|"Manage System"| AndroidApp
    
    %% Styling
    classDef userClass fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef appClass fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef backendClass fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef aiClass fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef apiClass fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef dataClass fill:#e0f2f1,stroke:#004d40,stroke-width:2px
    
    class Farmer,Admin userClass
    class ImageUpload,ChatInterface,VoiceChat,WeatherView,MarketView,CropManagement,CommunityFeed appClass
    class ImageDetectionAPI,ChatAPI,WeatherAPI,MarketAPI,CropAPI,FarmerAPI,PostsAPI,CommentsAPI backendClass
    class RoboflowModel,GeminiAI,DeepgramSTT aiClass
    class WeatherAPIExt,MarketAPIExt apiClass
    class Supabase,Redis,Firebase dataClass
```

## System Overview

### Key Components

1. **Android Application (Frontend)**
   - Image upload and disease detection
   - AI-powered chat assistant (text & voice)
   - Weather dashboard with 5-day forecast
   - Market price information
   - Farm and crop management
   - Community posts and social features

2. **FastAPI Backend Server**
   - RESTful API endpoints
   - Async request handling
   - Multi-language support (English, Hindi, etc.)
   - Session management

3. **AI & ML Services**
   - **Roboflow**: Plant disease and pest detection workflow
   - **Google Gemini AI**: 
     - Disease diagnosis and treatment recommendations
     - Conversational AI for farmer queries
     - Text-to-speech generation
     - Multi-language translation
   - **Deepgram**: Speech-to-text conversion

4. **External Data Sources**
   - **Weather API**: Real-time weather data and forecasts
   - **Government of India API**: Agricultural market prices

5. **Data Layer**
   - **Supabase**: PostgreSQL database + file storage
   - **Redis**: Chat history and session caching
   - **Firebase**: Push notifications and topic-based alerts

### Main User Flows

1. **Disease Detection**: Farmer uploads crop image → AI detects diseases/pests → Provides treatment recommendations
2. **AI Assistant**: Text/voice conversations about farming practices, crop management, etc.
3. **Weather Alerts**: Location-based weather monitoring with push notifications
4. **Market Intelligence**: Real-time commodity price information
5. **Farm Management**: Register farms, crops, and track farming activities
6. **Community**: Share posts, like/comment, learn from other farmers

### Technology Stack

- **Backend**: FastAPI (Python)
- **AI/ML**: Roboflow, Google Gemini AI, Deepgram
- **Database**: Supabase (PostgreSQL)
- **Cache**: Redis
- **Notifications**: Firebase Cloud Messaging
- **Frontend**: Android Application

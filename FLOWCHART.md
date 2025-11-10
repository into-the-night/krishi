# System Architecture - Sequence Diagram

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant AI as 🤖 AI Services<br>(Roboflow, Gemini, Deepgram)
    participant EXT as 🌐 External APIs<br>(Weather, Market)
    participant DB as 💾 Database<br>(Supabase, Redis, Firebase)
    
    rect rgb(255, 240, 245)
        Note over F,DB: AI Advisory (Disease Detection & Chat)
        F->>B: Upload image / Ask question / Send voice
        B->>AI: Analyze & generate response
        AI-->>B: Return predictions & advice
        B->>DB: Store data & context
        B-->>F: Display results
    end
    
    rect rgb(240, 248, 255)
        Note over F,DB: Data Services (Weather & Market)
        F->>B: Request weather/market data
        B->>DB: Get user location/preferences
        B->>EXT: Fetch external data
        EXT-->>B: Return data
        B->>AI: Translate (if needed)
        B->>DB: Send alerts/notifications
        B-->>F: Display information
    end
    
    rect rgb(245, 255, 245)
        Note over F,DB: Farm Management
        F->>B: Manage farmer/farm/crop data
        B->>DB: CRUD operations
        B->>DB: Subscribe to notifications
        B-->>F: Confirmation
    end
    
    rect rgb(255, 250, 240)
        Note over F,DB: Social Features (Posts & Community)
        F->>B: Create/view/interact with posts
        B->>DB: Fetch/update posts
        B->>AI: Translate content
        B-->>F: Display feed
    end
```

## System Components

### Frontend
- **📱 Android Application**: Mobile interface for farmers

### Backend
- **⚙️ Backend API**: FastAPI server

### AI Services
- **🤖 Roboflow**: Disease & pest detection
- **🤖 Gemini AI**: Chat, analysis, translation, TTS
- **🤖 Deepgram**: Speech-to-text

### External APIs
- **🌐 Weather API**: Weather forecasts
- **🌐 Market API**: Commodity prices

### Data Storage
- **💾 Supabase**: Database + file storage
- **💾 Redis**: Chat caching
- **💾 Firebase**: Push notifications

## Key Features

1. **AI Advisory**: Disease detection, text/voice chat, treatment recommendations
2. **Data Services**: Weather forecasts, market prices, alerts
3. **Farm Management**: Farmer profiles, farm & crop tracking
4. **Social Features**: Community posts, likes, comments

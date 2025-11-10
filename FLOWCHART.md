# System Architecture - Sequence Diagram

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant R as 🤖 Roboflow
    participant G as 🤖 Gemini AI
    participant D as 🤖 Deepgram
    participant W as 🌐 Weather API
    participant M as 🌐 Market API
    participant DB as 💾 Supabase
    participant C as 💾 Redis
    participant FCM as 💾 Firebase
    
    rect rgb(255, 240, 245)
        Note over F,DB: Feature 1: Disease Detection
        F->>B: Upload crop image
        B->>R: Detect disease & pests
        R-->>B: Return predictions
        B->>G: Generate treatment advice
        G-->>B: Return recommendations
        B->>DB: Save image
        B->>C: Store context
        B-->>F: Display results
    end
    
    rect rgb(240, 248, 255)
        Note over F,C: Feature 2: AI Chat Assistant
        F->>B: Send text message
        B->>C: Fetch chat history
        C-->>B: Return context
        B->>G: Generate AI response
        G-->>B: Return answer
        B->>C: Save conversation
        B-->>F: Display answer
    end
    
    rect rgb(245, 255, 245)
        Note over F,DB: Feature 3: Voice Chat
        F->>B: Send audio message
        B->>D: Convert speech to text
        D-->>B: Return text
        B->>C: Get history
        B->>G: Generate response
        G-->>B: Return text
        B->>G: Convert to speech
        G-->>B: Return audio
        B->>DB: Save audio file
        B->>C: Save conversation
        B-->>F: Return audio reply
    end
    
    rect rgb(255, 250, 240)
        Note over F,FCM: Feature 4: Weather Forecast
        F->>B: Request weather
        B->>DB: Get farm locations
        DB-->>B: Return locations
        B->>W: Fetch forecast data
        W-->>B: Return weather
        B->>G: Translate (if needed)
        G-->>B: Localized data
        B->>FCM: Send alerts
        FCM-->>F: Push notification
        B-->>F: Display forecast
    end
    
    rect rgb(250, 245, 255)
        Note over F,G: Feature 5: Market Prices
        F->>B: Request market prices
        B->>M: Query commodity data
        M-->>B: Return prices
        B->>G: Translate (if needed)
        G-->>B: Localized data
        B-->>F: Display prices
    end
    
    rect rgb(255, 255, 240)
        Note over F,FCM: Feature 6: Farm Management
        F->>B: Create farmer profile
        B->>DB: Save farmer
        DB-->>B: Confirm
        F->>B: Register farm & crop
        B->>DB: Save farm details
        B->>DB: Save crop details
        B->>FCM: Subscribe to alerts
        B-->>F: Confirmation
    end
    
    rect rgb(245, 250, 255)
        Note over F,DB: Feature 7: Community Posts
        F->>B: Create post
        B->>DB: Save post
        B-->>F: Confirm
        F->>B: View feed
        B->>DB: Fetch posts
        DB-->>B: Return posts
        B->>G: Translate content
        G-->>B: Localized posts
        B-->>F: Display feed
        F->>B: Like/Comment
        B->>DB: Update post
        B-->>F: Confirm
    end
```

## System Components

### Frontend
- **📱 Android Application**: Mobile interface for farmers

### Backend
- **⚙️ Backend API**: FastAPI server handling all requests

### AI/ML Services
- **🤖 Roboflow**: Plant disease & pest detection
- **🤖 Gemini AI**: Chat assistant, analysis generation, translation, text-to-speech
- **🤖 Deepgram**: Speech-to-text conversion

### External APIs
- **🌐 Weather API**: Real-time weather forecasts
- **🌐 Market API**: Agricultural commodity prices (Government of India)

### Data Storage
- **💾 Supabase**: PostgreSQL database + file storage
- **💾 Redis**: Chat history caching
- **💾 Firebase**: Push notifications & topic subscriptions

## Key Features

1. **Disease Detection**: AI-powered crop disease identification with treatment recommendations
2. **AI Chat Assistant**: Context-aware text chat for farming queries
3. **Voice Chat**: Speech-based interaction with AI assistant
4. **Weather Forecast**: Location-based weather monitoring with alerts
5. **Market Prices**: Real-time commodity pricing information
6. **Farm Management**: Track farms, crops, and farming activities
7. **Community Posts**: Social features for knowledge sharing among farmers

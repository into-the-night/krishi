# System Architecture - Sequence Diagrams

## 1. Disease Detection Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant R as 🤖 Roboflow
    participant G as 🤖 Gemini AI
    participant DB as 💾 Supabase
    participant C as 💾 Redis
    
    F->>B: POST /image_detection/detect (crop image)
    B->>R: Analyze image for diseases/pests
    R-->>B: Return predictions (disease, pest, confidence)
    B->>G: Generate diagnosis & treatment advice
    G-->>B: Return detailed recommendations
    B->>DB: Save image to storage
    DB-->>B: Return image URL
    B->>C: Store chat context
    B-->>F: Return analysis & recommendations
    F->>F: Display results to farmer
```

## 2. AI Chat Assistant Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant C as 💾 Redis
    participant G as 🤖 Gemini AI
    
    F->>B: POST /chat/message (user question)
    B->>C: Fetch recent chat history
    C-->>B: Return last 10 messages
    B->>G: Send question + context
    G-->>B: Generate AI response
    B->>C: Save user message & AI response
    B-->>F: Return AI response
    F->>F: Display answer to farmer
```

## 3. Voice Chat Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant D as 🤖 Deepgram
    participant C as 💾 Redis
    participant G as 🤖 Gemini AI
    participant DB as 💾 Supabase
    
    F->>B: POST /chat/voice (audio file)
    B->>D: Convert speech to text
    D-->>B: Return transcribed text
    B->>C: Fetch chat history
    C-->>B: Return context
    B->>G: Generate text response
    G-->>B: Return AI reply
    B->>G: Convert text to speech
    G-->>B: Return audio file
    B->>DB: Save audio to storage
    DB-->>B: Return audio URL
    B->>C: Save conversation
    B-->>F: Return text + audio URL
    F->>F: Play audio response
```

## 4. Weather Forecast Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant DB as 💾 Supabase
    participant W as 🌐 Weather API
    participant G as 🤖 Gemini AI
    participant FCM as 💾 Firebase
    
    F->>B: GET /weather/get (farmer_id)
    B->>DB: Fetch farmer's farm locations
    DB-->>B: Return districts/states
    loop For each farm
        B->>W: Request 5-day forecast
        W-->>B: Return weather data
        alt Language != English
            B->>G: Translate weather data
            G-->>B: Return translated data
        end
    end
    alt Severe weather detected
        B->>FCM: Send weather alert notification
        FCM-->>F: Push notification
    end
    B-->>F: Return weather forecasts
    F->>F: Display weather dashboard
```

## 5. Market Prices Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant M as 🌐 Gov Market API
    participant G as 🤖 Gemini AI
    
    F->>B: POST /market/get (filters: state, commodity, etc.)
    B->>M: Query market data with filters
    M-->>B: Return commodity prices
    alt Language != English
        B->>G: Translate market data
        G-->>B: Return translated data
    end
    B-->>F: Return market prices
    F->>F: Display price information
```

## 6. Farm & Crop Registration Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant DB as 💾 Supabase
    participant FCM as 💾 Firebase
    
    F->>B: POST /farmer/create (name, mobile, language)
    B->>DB: Create farmer profile
    DB-->>B: Return farmer_id
    B-->>F: Return farmer profile
    
    F->>B: POST /crops/create (farm details, crop info)
    B->>DB: Create farm record
    DB-->>B: Return farm_id
    B->>DB: Create crop record
    DB-->>B: Return crop details
    B->>DB: Check if location exists
    alt New location
        B->>DB: Create location with topic
        B->>FCM: Subscribe to weather alerts topic
    end
    B-->>F: Return farm & crop details
    F->>F: Display confirmation
```

## 7. Community Posts Flow

```mermaid
sequenceDiagram
    participant F as 📱 Android App
    participant B as ⚙️ Backend API
    participant DB as 💾 Supabase
    participant G as 🤖 Gemini AI
    
    rect rgb(240, 248, 255)
        Note over F,DB: Create Post
        F->>B: POST /posts/create (content, image)
        B->>DB: Save post
        DB-->>B: Return post_id
        B-->>F: Confirmation
    end
    
    rect rgb(255, 248, 240)
        Note over F,G: View Feed
        F->>B: GET /posts/feed (limit, language)
        B->>DB: Fetch recent posts
        DB-->>B: Return posts
        alt Language != English
            B->>G: Translate post content
            G-->>B: Return translated posts
        end
        B-->>F: Return feed
        F->>F: Display community feed
    end
    
    rect rgb(240, 255, 240)
        Note over F,DB: Like/Comment
        F->>B: POST /posts/like (post_id)
        B->>DB: Increment like count
        DB-->>B: Confirmation
        B-->>F: Success
    end
```

## System Components

### Frontend
- **📱 Android Application**: Mobile interface for farmers

### Backend
- **⚙️ Backend API**: FastAPI server handling all requests

### AI/ML Services
- **🤖 Roboflow**: Plant disease & pest detection
- **🤖 Gemini AI**: Chat assistant, analysis, translation, TTS
- **🤖 Deepgram**: Speech-to-text conversion

### External APIs
- **🌐 Weather API**: Real-time weather forecasts
- **🌐 Gov Market API**: Agricultural commodity prices

### Data Storage
- **💾 Supabase**: PostgreSQL database + file storage
- **💾 Redis**: Chat history caching
- **💾 Firebase**: Push notifications

## Key Features

1. **Disease Detection**: AI-powered crop disease identification with treatment recommendations
2. **AI Assistant**: Context-aware chat (text & voice) for farming queries
3. **Weather Alerts**: Location-based forecasts with push notifications
4. **Market Intelligence**: Real-time commodity pricing
5. **Farm Management**: Track farms, crops, and farming activities
6. **Community**: Social features for knowledge sharing

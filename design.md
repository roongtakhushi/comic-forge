# ComicForge - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Frontend                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  index.html  │  │ gallery.html │  │   auth.js    │      │
│  │  script.js   │  │  gallery.js  │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │              │
│         └──────────────────┴──────────────────┘              │
│                            │                                 │
│                            │ HTTP/REST                       │
└────────────────────────────┼─────────────────────────────────┘
                             │
┌────────────────────────────┼─────────────────────────────────┐
│                         Backend                              │
│                            │                                 │
│  ┌─────────────────────────▼──────────────────────────┐     │
│  │              Express Server (server.js)            │     │
│  └─────────────────────────┬──────────────────────────┘     │
│                            │                                 │
│         ┌──────────────────┼──────────────────┐             │
│         │                  │                  │             │
│  ┌──────▼──────┐  ┌────────▼────────┐  ┌─────▼──────┐      │
│  │   Routes    │  │   Middleware    │  │  Services  │      │
│  │             │  │                 │  │            │      │
│  │ comics.js   │  │    auth.js      │  │ gemini.js  │      │
│  │ auth.js     │  │                 │  │ imageGen.js│      │
│  │ test.js     │  │                 │  │ assembler  │      │
│  └─────────────┘  └─────────────────┘  └────────────┘      │
│                                              │               │
└──────────────────────────────────────────────┼───────────────┘
                                               │
                    ┌──────────────────────────┼──────────────┐
                    │                          │              │
            ┌───────▼────────┐     ┌──────────▼────────┐     │
            │  External APIs  │     │    Supabase       │     │
            │                 │     │                   │     │
            │ Google Gemini   │     │  PostgreSQL DB    │     │
            │ Hugging Face    │     │  Auth Service     │     │
            └─────────────────┘     └───────────────────┘     │
                                                               │
                                    External Services          │
                                                               │
                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

**Frontend:**
- HTML5, CSS3 (Tailwind CSS)
- Vanilla JavaScript (ES6 modules)
- Supabase JS Client
- Google Fonts (Poppins, Inter, Noto Sans Devanagari)

**Backend:**
- Node.js v16+
- Express.js v4
- Google Generative AI SDK
- Hugging Face Inference SDK
- Sharp (image processing)
- Supabase JS Client

**Database & Auth:**
- Supabase (PostgreSQL + Auth)
- Row Level Security (RLS)

**Deployment:**
- Frontend: Vercel/Netlify
- Backend: Render/Railway/Vercel Functions
- Database: Supabase Cloud

## 2. Component Design

### 2.1 Frontend Components

#### 2.1.1 Homepage (index.html + script.js)

**Responsibilities:**
- Display hero section with app description
- Provide story input form with validation
- Display art style selection cards
- Display language selection buttons
- Show sample story cards
- Display generation progress with 4 phases
- Show generated comic preview
- Provide download and save actions

**Key Functions:**
- `updateProgress(percentage, phase)` - Update progress bar and phase indicators
- `generateComic()` - Main comic generation flow
- `validateInput()` - Validate story word count
- `saveToLocalStorage()` - Persist current state
- `restoreFromLocalStorage()` - Restore state on page load

**State Management:**
- `selectedStyle` - Currently selected art style
- `selectedLanguage` - Currently selected language
- `currentComic` - Generated comic data (story, style, image, language)

#### 2.1.2 Gallery (gallery.html + gallery.js)

**Responsibilities:**
- Display grid of user's saved comics
- Show loading and empty states
- Provide comic viewing modal
- Enable comic download from gallery
- Enable comic deletion with confirmation

**Key Functions:**
- `loadComics()` - Fetch comics from API
- `displayComics()` - Render comics grid
- `viewComic(id)` - Open comic in modal
- `downloadComic(id)` - Download comic as PNG
- `deleteComic(id)` - Delete comic with confirmation

**State Management:**
- `comics` - Array of user's comics
- `comicToDelete` - ID of comic pending deletion
- `currentViewedId` - ID of comic currently in modal

#### 2.1.3 Authentication (auth.js)

**Responsibilities:**
- Initialize Supabase client
- Manage authentication state
- Handle sign up, sign in, sign out
- Update UI based on auth state
- Provide auth token for API requests

**Key Functions:**
- `initAuth()` - Initialize auth and listen for changes
- `signUp(email, password, name)` - Create new account
- `signIn(email, password)` - Authenticate user
- `signOut()` - End session
- `getCurrentUser()` - Get current user object
- `getAuthToken()` - Get JWT token
- `updateUIForAuthState(isAuthenticated)` - Show/hide auth elements

**State Management:**
- `currentUser` - Current user object
- `currentSession` - Current session with token

### 2.2 Backend Components

#### 2.2.1 Server (server.js)

**Responsibilities:**
- Initialize Express application
- Configure middleware (CORS, JSON parsing)
- Register route handlers
- Validate environment variables
- Provide health check endpoints
- Handle global errors

**Middleware:**
- CORS with origin validation
- JSON body parser (50MB limit for base64 images)
- URL-encoded body parser

**Routes:**
- `/api/*` - Comics routes
- `/api/auth/*` - Auth routes
- `/api/*` - Test routes
- `/health` - Health check
- `/api/debug-env` - Environment variable check

#### 2.2.2 Routes

**comics.js:**
- `POST /api/generate-comic` - Generate new comic (public)
- `GET /api/comics` - Get user's comics (authenticated)
- `POST /api/comics` - Save comic (authenticated)
- `DELETE /api/comics/:id` - Delete comic (authenticated)

**auth.js:**
- `POST /api/auth/signup` - Create account
- `POST /api/auth/signin` - Sign in
- `POST /api/auth/signout` - Sign out
- `GET /api/auth/user` - Get current user (authenticated)

**test.js:**
- `GET /api/test` - Test endpoint
- `GET /api/ping` - Simple ping

#### 2.2.3 Services

**gemini.js:**
- `breakStoryIntoScenes(story, language)` - Break story into 4 scenes
  - Input: Story text (10-200 words), language
  - Output: Array of 4 scene descriptions
  - Implementation: Simple sentence/word splitting (fallback from AI)
  - Handles both English and Hindi text

**imageGenerator.js:**
- `generatePanelImage(sceneDescription, style, retries)` - Generate single panel
  - Input: Scene description, art style, retry count
  - Output: Image buffer (PNG)
  - Uses Stable Diffusion XL as primary model
  - Falls back to sdxl-turbo on failure
  - Implements exponential backoff retry logic
  
- `generateAllPanels(scenes, style)` - Generate all 4 panels
  - Input: Array of 4 scenes, art style
  - Output: Array of 4 image buffers
  - Generates sequentially with 2-second delays
  - Prevents rate limiting
  
- `enhanceSceneWithStyle(scene, style)` - Add style-specific prompts
  - Input: Base scene description, art style
  - Output: Enhanced prompt for image generation
  - Applies style prefix and suffix

**comicAssembler.js:**
- `assembleComic(imageBuffers, title, scenes)` - Assemble final comic
  - Input: 4 image buffers, title, scene descriptions
  - Output: Final comic image buffer
  - Creates 2x2 grid layout
  - Adds panel numbers (1-4)
  - Adds scene captions at bottom of each panel
  - Adds title bar at top
  - Uses Sharp for image composition
  
- `bufferToBase64(buffer)` - Convert buffer to data URI
  - Input: Image buffer
  - Output: Base64 data URI string
  - Detects SVG vs PNG

#### 2.2.4 Middleware

**auth.js:**
- `authenticateToken(req, res, next)` - Verify JWT token
  - Extracts token from Authorization header
  - Validates token with Supabase
  - Attaches user to request object
  - Returns 401 if invalid

#### 2.2.5 Database Client

**db/supabase.js:**
- Initialize Supabase client with URL and service key
- Provide client for database operations
- Used by routes for CRUD operations

## 3. Data Flow

### 3.1 Comic Generation Flow

```
1. User enters story and selects style/language
2. Frontend validates input (10-200 words)
3. Frontend sends POST /api/generate-comic
   {
     story: "...",
     style: "modern-indie",
     language: "english"
   }
4. Backend receives request
5. gemini.js breaks story into 4 scenes
6. imageGenerator.js generates 4 panel images
   - Enhances each scene with style prompts
   - Calls Hugging Face API for each panel
   - Retries on failure
7. comicAssembler.js assembles final comic
   - Creates 2x2 grid
   - Adds panel numbers and captions
   - Adds title bar
8. Backend converts to base64
9. Backend returns { comic: "data:image/png;base64,..." }
10. Frontend displays comic
11. Frontend saves to localStorage
```

### 3.2 Authentication Flow

```
Sign Up:
1. User fills sign up form (name, email, password)
2. Frontend calls signUp(email, password, name)
3. Supabase creates user account
4. Supabase sends verification email
5. User verifies email
6. User can sign in

Sign In:
1. User fills sign in form (email, password)
2. Frontend calls signIn(email, password)
3. Supabase validates credentials
4. Supabase returns session with JWT token
5. Frontend stores session
6. Frontend updates UI (show user menu, hide auth buttons)
7. Auth state listener triggers updateUIForAuthState()

Sign Out:
1. User clicks sign out
2. Frontend calls signOut()
3. Supabase invalidates session
4. Frontend clears session
5. Frontend redirects to homepage
```

### 3.3 Save Comic Flow

```
1. User clicks "Save to Gallery"
2. Frontend checks if user is authenticated
3. If not authenticated, prompt to sign in
4. If authenticated, get JWT token
5. Frontend sends POST /api/comics
   Headers: { Authorization: "Bearer <token>" }
   Body: {
     story_text: "...",
     style_selected: "modern-indie",
     image_data: "data:image/png;base64,...",
     language: "english"
   }
6. Backend validates token (auth middleware)
7. Backend extracts user_id from token
8. Backend inserts into comics table
   {
     user_id: <from token>,
     story_text: "...",
     style_selected: "...",
     image_data: "...",
     language: "...",
     created_at: NOW()
   }
9. Backend returns { success: true, comic: {...} }
10. Frontend shows success message
```

### 3.4 Gallery Load Flow

```
1. User navigates to gallery.html
2. Frontend initializes auth
3. Frontend checks if user is authenticated
4. If not authenticated, redirect to homepage
5. If authenticated, get JWT token
6. Frontend sends GET /api/comics
   Headers: { Authorization: "Bearer <token>" }
7. Backend validates token
8. Backend queries comics table
   SELECT * FROM comics WHERE user_id = <from token>
   ORDER BY created_at DESC
9. Backend returns { comics: [...] }
10. Frontend displays comics in grid
```

### 3.5 Delete Comic Flow

```
1. User clicks delete button on comic card
2. Frontend shows confirmation modal
3. User confirms deletion
4. Frontend gets JWT token
5. Frontend sends DELETE /api/comics/:id
   Headers: { Authorization: "Bearer <token>" }
6. Backend validates token
7. Backend checks if comic belongs to user
   SELECT * FROM comics WHERE id = :id AND user_id = <from token>
8. If authorized, delete comic
   DELETE FROM comics WHERE id = :id
9. Backend returns { success: true }
10. Frontend removes comic from local array
11. Frontend re-renders grid
```

## 4. Database Design

### 4.1 Schema

```sql
-- Comics table
CREATE TABLE comics (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  story_text TEXT NOT NULL,
  style_selected VARCHAR(50) NOT NULL,
  image_data TEXT NOT NULL,
  language VARCHAR(10) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  is_public BOOLEAN DEFAULT FALSE
);

-- Indexes
CREATE INDEX idx_comics_user_id ON comics(user_id);
CREATE INDEX idx_comics_created_at ON comics(created_at DESC);

-- Row Level Security
ALTER TABLE comics ENABLE ROW LEVEL SECURITY;

-- RLS Policies
CREATE POLICY "Users can view their own comics"
  ON comics FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert their own comics"
  ON comics FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own comics"
  ON comics FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users can delete their own comics"
  ON comics FOR DELETE
  USING (auth.uid() = user_id);

CREATE POLICY "Anyone can view public comics"
  ON comics FOR SELECT
  USING (is_public = true);
```

### 4.2 Data Relationships

```
auth.users (managed by Supabase)
    │
    │ 1:N
    │
    ▼
comics
```

### 4.3 Data Constraints

- `user_id`: NOT NULL, foreign key to auth.users
- `story_text`: NOT NULL, TEXT (no length limit)
- `style_selected`: NOT NULL, VARCHAR(50)
- `image_data`: NOT NULL, TEXT (base64 encoded)
- `language`: NOT NULL, VARCHAR(10)
- `created_at`: Default NOW()
- `is_public`: Default FALSE

## 5. API Design

### 5.1 Comic Generation

**Endpoint:** `POST /api/generate-comic`

**Authentication:** None (public)

**Request:**
```json
{
  "story": "Once upon a time in a village...",
  "style": "modern-indie",
  "language": "english"
}
```

**Response (Success):**
```json
{
  "comic": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
}
```

**Response (Error):**
```json
{
  "error": "Failed to generate image after all retries"
}
```

**Status Codes:**
- 200: Success
- 400: Invalid input
- 500: Server error

### 5.2 Get User Comics

**Endpoint:** `GET /api/comics`

**Authentication:** Required (JWT)

**Headers:**
```
Authorization: Bearer <token>
```

**Response (Success):**
```json
{
  "comics": [
    {
      "id": "uuid",
      "user_id": "uuid",
      "story_text": "...",
      "style_selected": "modern-indie",
      "image_data": "data:image/png;base64,...",
      "language": "english",
      "created_at": "2024-01-15T10:30:00Z",
      "is_public": false
    }
  ]
}
```

**Status Codes:**
- 200: Success
- 401: Unauthorized
- 500: Server error

### 5.3 Save Comic

**Endpoint:** `POST /api/comics`

**Authentication:** Required (JWT)

**Headers:**
```
Authorization: Bearer <token>
```

**Request:**
```json
{
  "story_text": "Once upon a time...",
  "style_selected": "modern-indie",
  "image_data": "data:image/png;base64,...",
  "language": "english"
}
```

**Response (Success):**
```json
{
  "success": true,
  "comic": {
    "id": "uuid",
    "user_id": "uuid",
    "story_text": "...",
    "style_selected": "modern-indie",
    "image_data": "...",
    "language": "english",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

**Status Codes:**
- 201: Created
- 400: Invalid input
- 401: Unauthorized
- 500: Server error

### 5.4 Delete Comic

**Endpoint:** `DELETE /api/comics/:id`

**Authentication:** Required (JWT)

**Headers:**
```
Authorization: Bearer <token>
```

**Response (Success):**
```json
{
  "success": true,
  "message": "Comic deleted successfully"
}
```

**Status Codes:**
- 200: Success
- 401: Unauthorized
- 403: Forbidden (not owner)
- 404: Not found
- 500: Server error

### 5.5 Sign Up

**Endpoint:** `POST /api/auth/signup`

**Authentication:** None

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "name": "John Doe"
}
```

**Response (Success):**
```json
{
  "success": true,
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
```

**Status Codes:**
- 201: Created
- 400: Invalid input or user exists
- 500: Server error

### 5.6 Sign In

**Endpoint:** `POST /api/auth/signin`

**Authentication:** None

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response (Success):**
```json
{
  "success": true,
  "session": {
    "access_token": "jwt-token",
    "user": {
      "id": "uuid",
      "email": "user@example.com"
    }
  }
}
```

**Status Codes:**
- 200: Success
- 401: Invalid credentials
- 500: Server error

## 6. UI/UX Design

### 6.1 Color Palette

```css
--saffron: #FF6B35;      /* Primary accent */
--rich-green: #2D6A4F;   /* Success, secondary */
--royal-blue: #1E40AF;   /* Links, info */
--cream: #FFF8F0;        /* Background */
--charcoal: #1F2937;     /* Text */
--vibrant-red: #DC2626;  /* Error, delete */
```

### 6.2 Typography

- **Headings:** Poppins (Bold, 600-700 weight)
- **Body:** Inter (Regular, 400 weight)
- **Hindi:** Noto Sans Devanagari

### 6.3 Layout Structure

**Homepage:**
```
┌─────────────────────────────────────────┐
│           Navigation Bar                 │
├─────────────────────────────────────────┤
│           Hero Section                   │
│     (Title, Description, CTA)            │
├─────────────────────────────────────────┤
│        Sample Stories Grid               │
│     (3 cards with examples)              │
├─────────────────────────────────────────┤
│        Comic Generator                   │
│  ┌───────────────────────────────────┐  │
│  │  Story Input (textarea)           │  │
│  │  Word Counter                     │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  Art Style Selection (3 cards)    │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  Language Selection (2 buttons)   │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  Generate Button                  │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  Progress Bar (4 phases)          │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  Comic Preview                    │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  Action Buttons (Download, Save)  │  │
│  └───────────────────────────────────┘  │
├─────────────────────────────────────────┤
│           Footer                         │
└─────────────────────────────────────────┘
```

**Gallery:**
```
┌─────────────────────────────────────────┐
│           Navigation Bar                 │
├─────────────────────────────────────────┤
│           Page Header                    │
│     (Title, User Info)                   │
├─────────────────────────────────────────┤
│        Comics Grid (3 columns)           │
│  ┌──────┐  ┌──────┐  ┌──────┐          │
│  │Comic │  │Comic │  │Comic │          │
│  │Card  │  │Card  │  │Card  │          │
│  └──────┘  └──────┘  └──────┘          │
│  ┌──────┐  ┌──────┐  ┌──────┐          │
│  │Comic │  │Comic │  │Comic │          │
│  │Card  │  │Card  │  │Card  │          │
│  └──────┘  └──────┘  └──────┘          │
├─────────────────────────────────────────┤
│           Footer                         │
└─────────────────────────────────────────┘
```

### 6.4 Responsive Breakpoints

- **Mobile:** < 640px (1 column)
- **Tablet:** 640px - 1024px (2 columns)
- **Desktop:** > 1024px (3 columns)

### 6.5 Animation & Transitions

- Button hover: 200ms ease
- Card hover: 300ms ease with scale(1.02)
- Modal fade in: 300ms ease
- Progress bar: 500ms ease
- Comic fade in: 500ms ease

## 7. Security Design

### 7.1 Authentication Security

- Passwords hashed by Supabase (bcrypt)
- JWT tokens with 24-hour expiration
- Tokens validated on every protected request
- Session stored in Supabase client (httpOnly cookies)

### 7.2 Authorization

- Row Level Security enforces data isolation
- Users can only access their own comics
- Middleware validates token before database operations
- User ID extracted from validated token, not request body

### 7.3 Input Validation

- Story length validated (10-200 words)
- Style validated against allowed values
- Language validated against allowed values
- SQL injection prevented by parameterized queries
- XSS prevented by React-like escaping in templates

### 7.4 API Security

- CORS configured for specific origins
- Rate limiting recommended for production
- API keys stored in environment variables
- HTTPS required for production
- Request size limited to 50MB

### 7.5 Data Security

- Sensitive data never logged
- API keys never exposed to frontend
- Database credentials secured
- Environment variables not committed to git

## 8. Error Handling

### 8.1 Frontend Error Handling

- Network errors: Show user-friendly message
- Validation errors: Show inline validation
- Auth errors: Redirect to sign in
- Generation errors: Show retry option
- Loading states: Show spinners and progress

### 8.2 Backend Error Handling

- Try-catch blocks around async operations
- Errors logged to console (production: use logging service)
- Generic error messages to users (no stack traces)
- Specific error codes for debugging
- Graceful degradation (fallback models)

### 8.3 Error Messages

**User-Facing:**
- "Failed to generate comic. Please try again."
- "Please sign in to save comics."
- "Story must be between 10 and 200 words."
- "Failed to load comics. Please refresh."

**Developer-Facing (logs):**
- "Hugging Face API error: 429 Too Many Requests"
- "Supabase connection failed: timeout"
- "Sharp assembly error: invalid buffer"

## 9. Performance Optimization

### 9.1 Frontend Optimization

- Lazy load images in gallery
- Debounce input validation
- Cache generated comics in localStorage
- Minimize DOM manipulations
- Use CSS transforms for animations
- Compress images before upload (future)

### 9.2 Backend Optimization

- Sequential image generation (avoid rate limits)
- Retry logic with exponential backoff
- Connection pooling for database
- Caching for repeated prompts (future)
- Image compression (future)
- CDN for static assets (future)

### 9.3 Database Optimization

- Indexes on user_id and created_at
- Limit query results (pagination future)
- Avoid N+1 queries
- Use connection pooling

## 10. Testing Strategy

### 10.1 Unit Tests

- Test individual service functions
- Test utility functions
- Test validation logic
- Mock external API calls

### 10.2 Integration Tests

- Test API endpoints
- Test database operations
- Test authentication flow
- Test comic generation flow

### 10.3 E2E Tests

- Test complete user flows
- Test sign up → generate → save → view
- Test error scenarios
- Test responsive design

### 10.4 Manual Testing

- Test on different browsers
- Test on different devices
- Test with different story lengths
- Test with Hindi text
- Test rate limiting behavior

## 11. Deployment Architecture

### 11.1 Frontend Deployment (Vercel)

```
GitHub Repository
    │
    ▼
Vercel Build
    │
    ├─ Build Tailwind CSS
    ├─ Optimize assets
    └─ Deploy to CDN
    │
    ▼
Production URL
```

### 11.2 Backend Deployment (Render/Railway)

```
GitHub Repository
    │
    ▼
Platform Build
    │
    ├─ npm install
    ├─ Set environment variables
    └─ Start server
    │
    ▼
Production API URL
```

### 11.3 Environment Variables

**Frontend:**
- None (uses public Supabase keys)

**Backend:**
- `GEMINI_API_KEY`
- `HUGGINGFACE_API_KEY`
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `PORT`
- `NODE_ENV`

### 11.4 CORS Configuration

Update `backend/server.js` with production URLs:
```javascript
const allowedOrigins = [
  'http://localhost:5500',
  'https://comicforge.vercel.app',
  'https://comicforge-production.up.railway.app'
];
```

## 12. Monitoring & Logging

### 12.1 Logging

- Console logs for development
- Structured logging for production (Winston, Pino)
- Log levels: ERROR, WARN, INFO, DEBUG
- Log API errors with context
- Log generation times

### 12.2 Monitoring

- Server uptime monitoring
- API response time tracking
- Error rate tracking
- User activity metrics
- Database query performance

### 12.3 Alerts

- Server down alerts
- High error rate alerts
- API quota warnings
- Database connection failures

## 13. Future Improvements

### 13.1 Technical Debt

- Replace base64 storage with cloud storage
- Implement proper caching layer
- Add queue system for generation
- Implement WebSocket for real-time updates
- Add comprehensive test suite
- Implement CI/CD pipeline

### 13.2 Feature Enhancements

- Public comic sharing
- Comic editing and regeneration
- More art styles
- Custom panel layouts
- Comic series/collections
- Social features
- Export to PDF
- Print-ready formats

### 13.3 Performance Improvements

- Image optimization and compression
- Lazy loading for gallery
- Pagination for large galleries
- Search and filtering
- Caching for repeated prompts
- CDN for image delivery

# 🔌 API Specifications Document
## Comprehensive API Design for Ashish Tandon Portfolio

---

## 🏗️ API Architecture Overview

### **REST API Design Principles**
```typescript
const apiDesignPrinciples = {
  versioning: "URL versioning (/api/v1/)",
  authentication: "JWT tokens + API keys for services",
  rateLimit: "100 requests/minute per IP, 1000/hour per user",
  caching: "ETags + Cache-Control headers",
  errorHandling: "Consistent error response format",
  documentation: "OpenAPI 3.0 specification",
  testing: "Automated contract testing"
};
```

---

## 🤖 AI Services API

### **Content Generation API**
```typescript
// POST /api/v1/ai/content/generate
interface ContentGenerationRequest {
  prompt: string;
  contentType: 'bio' | 'blog-post' | 'technical-explanation' | 'story' | 'summary';
  context: {
    visitorProfile?: VisitorProfile;
    section?: string;
    language?: string;
    tone?: 'professional' | 'casual' | 'academic' | 'humorous';
  };
  maxLength?: number;
  temperature?: number; // 0.1-1.0
}

interface ContentGenerationResponse {
  content: string;
  confidence: number;
  suggestions: string[];
  metadata: {
    model: string;
    tokens: number;
    processingTime: number;
    cached: boolean;
  };
}
```

### **Translation API**
```typescript
// POST /api/v1/ai/translate
interface TranslationRequest {
  text: string;
  targetLanguage: string;
  sourceLanguage?: string;
  context: 'professional' | 'academic' | 'technical' | 'casual';
  preserveFormatting: boolean;
  technicalTerms?: string[];
}

interface TranslationResponse {
  translatedText: string;
  confidence: number;
  detectedLanguage?: string;
  alternativeTranslations: string[];
  metadata: {
    service: 'google' | 'azure' | 'aws';
    charactersProcessed: number;
    processingTime: number;
  };
}
```

### **Voice Synthesis API**
```typescript
// POST /api/v1/ai/voice/synthesize
interface VoiceSynthesisRequest {
  text: string;
  language: string;
  voice?: 'ashish-professional' | 'ashish-casual' | 'ashish-teaching';
  emotion?: 'neutral' | 'enthusiastic' | 'serious' | 'humorous';
  speed?: number; // 0.5-2.0
  format: 'mp3' | 'wav' | 'ogg';
}

interface VoiceSynthesisResponse {
  audioUrl: string;
  duration: number;
  fileSize: number;
  metadata: {
    model: string;
    language: string;
    processingTime: number;
  };
}
```

### **Image Analysis API**
```typescript
// POST /api/v1/ai/vision/analyze
interface ImageAnalysisRequest {
  imageUrl: string;
  analysisTypes: ('objects' | 'text' | 'faces' | 'accessibility' | 'quality')[];
  generateDescription: boolean;
  language?: string;
}

interface ImageAnalysisResponse {
  objects: DetectedObject[];
  text?: ExtractedText[];
  faces?: FaceAnalysis[];
  accessibility: {
    altText: string;
    colorContrast: number;
    readabilityScore: number;
  };
  quality: {
    resolution: { width: number; height: number };
    sharpness: number;
    brightness: number;
    contrast: number;
  };
}
```

---

## 👤 User & Analytics API

### **Visitor Tracking API**
```typescript
// POST /api/v1/analytics/track
interface AnalyticsEvent {
  eventType: 'page_view' | 'interaction' | 'conversion' | 'error';
  visitorId: string;
  sessionId: string;
  timestamp: string;
  data: {
    page?: string;
    section?: string;
    element?: string;
    action?: string;
    value?: number;
    metadata?: Record<string, any>;
  };
  context: {
    userAgent: string;
    referrer?: string;
    viewport: { width: number; height: number };
    location?: { country: string; city?: string };
    language: string;
  };
}

// GET /api/v1/analytics/insights
interface AnalyticsInsights {
  visitors: {
    total: number;
    unique: number;
    returning: number;
    bounceRate: number;
  };
  engagement: {
    averageSessionDuration: number;
    pagesPerSession: number;
    topPages: PageStats[];
    topSections: SectionStats[];
  };
  conversions: {
    contactFormSubmissions: number;
    downloadRequests: number;
    speakingInquiries: number;
    certificationViews: number;
  };
  aiInteractions: {
    chatbotEngagements: number;
    voiceCommands: number;
    translationRequests: number;
    personalizationTriggers: number;
  };
}
```

### **Personalization API**
```typescript
// GET /api/v1/personalization/profile/{visitorId}
interface VisitorProfile {
  id: string;
  interests: string[];
  visitHistory: VisitHistoryItem[];
  preferences: {
    language: string;
    theme: 'light' | 'dark' | 'auto';
    animations: boolean;
    accessibility: AccessibilityPreferences;
  };
  classification: {
    persona: 'corporate' | 'academic' | 'startup' | 'student' | 'organizer';
    confidence: number;
    indicators: string[];
  };
  engagement: {
    totalTime: number;
    sessionCount: number;
    averageDepth: number;
    conversionEvents: string[];
  };
}

// POST /api/v1/personalization/recommend
interface RecommendationRequest {
  visitorId: string;
  currentSection: string;
  context: 'navigation' | 'content' | 'related';
  limit?: number;
}

interface RecommendationResponse {
  recommendations: Recommendation[];
  reasoning: string;
  confidence: number;
}
```

---

## 📊 Professional Data API

### **LinkedIn Integration API**
```typescript
// GET /api/v1/professional/linkedin/profile
interface LinkedInProfile {
  basicInfo: {
    name: string;
    headline: string;
    location: string;
    connections: number;
    profileUrl: string;
  };
  experience: ExperienceItem[];
  education: EducationItem[];
  skills: Skill[];
  posts: LinkedInPost[];
  lastUpdated: string;
}

// GET /api/v1/professional/linkedin/activity
interface LinkedInActivity {
  recentPosts: {
    id: string;
    text: string;
    publishedAt: string;
    likes: number;
    comments: number;
    shares: number;
    url: string;
  }[];
  profileViews: number;
  searchAppearances: number;
  connectionRequests: number;
}
```

### **GitHub Integration API**
```typescript
// GET /api/v1/professional/github/profile
interface GitHubProfile {
  user: {
    login: string;
    name: string;
    bio: string;
    location: string;
    company: string;
    followers: number;
    following: number;
    publicRepos: number;
  };
  repositories: Repository[];
  contributions: ContributionData;
  languages: LanguageStats;
  lastUpdated: string;
}

// GET /api/v1/professional/github/activity
interface GitHubActivity {
  recentCommits: Commit[];
  recentReleases: Release[];
  pullRequests: PullRequest[];
  issues: Issue[];
  contributionStreak: number;
  totalContributions: number;
}
```

### **OpenPolicy.me Integration API**
```typescript
// GET /api/v1/projects/openpolicy/metrics
interface OpenPolicyMetrics {
  users: {
    total: number;
    active: number;
    growth: {
      daily: number;
      weekly: number;
      monthly: number;
    };
  };
  engagement: {
    averageSessionTime: number;
    billsViewed: number;
    searchQueries: number;
    representativeLookups: number;
  };
  content: {
    billsSummarized: number;
    languagesSupported: string[];
    averageSummaryLength: number;
    accuracyRating: number;
  };
  feedback: {
    averageRating: number;
    totalReviews: number;
    featureRequests: number;
    bugReports: number;
  };
}

// GET /api/v1/projects/openpolicy/health
interface OpenPolicyHealth {
  api: {
    status: 'healthy' | 'degraded' | 'down';
    responseTime: number;
    uptime: number;
    errorRate: number;
  };
  database: {
    status: 'healthy' | 'degraded' | 'down';
    queryTime: number;
    connections: number;
  };
  aiServices: {
    summarization: ServiceHealth;
    translation: ServiceHealth;
    sentiment: ServiceHealth;
  };
}
```

---

## 🏠 Home Assistant Integration API

### **Smart Home Dashboard API**
```typescript
// GET /api/v1/homelab/status
interface HomeLabStatus {
  infrastructure: {
    proxmox: {
      status: 'online' | 'offline' | 'maintenance';
      vms: VirtualMachine[];
      resources: {
        cpu: number; // percentage
        memory: number; // percentage
        storage: number; // percentage
        uptime: number; // hours
      };
    };
    docker: {
      containers: Container[];
      networks: DockerNetwork[];
      volumes: Volume[];
    };
    networking: {
      router: NetworkDevice;
      switches: NetworkDevice[];
      accessPoints: NetworkDevice[];
      internetSpeed: { download: number; upload: number; ping: number };
    };
  };
  homeAssistant: {
    status: 'online' | 'offline';
    entities: number;
    automations: AutomationSummary[];
    sensors: SensorReading[];
    devices: Device[];
  };
}

// GET /api/v1/homelab/automations
interface HomeAutomation {
  id: string;
  name: string;
  description: string;
  triggers: Trigger[];
  conditions: Condition[];
  actions: Action[];
  lastTriggered?: string;
  executionCount: number;
  enabled: boolean;
  category: 'productivity' | 'security' | 'comfort' | 'energy' | 'entertainment';
}
```

### **Plant Monitoring API**
```typescript
// GET /api/v1/plants/status
interface PlantStatus {
  plants: Plant[];
  summary: {
    totalPlants: number;
    healthyPlants: number;
    plantsNeedingAttention: number;
    averageHealth: number;
  };
  todaysTasks: PlantTask[];
  environmentalData: {
    averageTemperature: number;
    averageHumidity: number;
    lightLevels: number;
  };
}

interface Plant {
  id: string;
  name: string;
  species: string;
  nickname?: string;
  location: string;
  acquired: string;
  sensors: {
    soilMoisture?: SensorReading;
    lightLevel?: SensorReading;
    temperature?: SensorReading;
    humidity?: SensorReading;
  };
  careSchedule: CareScheduleItem[];
  photos: PlantPhoto[];
  healthScore: number;
  carePhilosophy: string;
  lifeLessons: string[];
}
```

---

## 📝 Content Management API

### **Blog Management API**
```typescript
// GET /api/v1/blog/posts
interface BlogPost {
  id: string;
  title: string;
  slug: string;
  excerpt: string;
  content: string; // MDX format
  author: string;
  publishedAt: string;
  updatedAt: string;
  status: 'draft' | 'published' | 'archived';
  category: 'agile' | 'civic-tech' | 'teaching' | 'personal' | 'tech' | 'plants';
  tags: string[];
  readingTime: number;
  seo: {
    metaDescription: string;
    keywords: string[];
    canonicalUrl?: string;
  };
  analytics: {
    views: number;
    uniqueViews: number;
    averageTimeSpent: number;
    engagementRate: number;
  };
}

// POST /api/v1/blog/ai/suggest
interface BlogSuggestionRequest {
  category?: string;
  keywords?: string[];
  audience?: 'technical' | 'general' | 'academic' | 'corporate';
  length?: 'short' | 'medium' | 'long';
  tone?: 'professional' | 'casual' | 'humorous';
}

interface BlogSuggestionResponse {
  suggestions: {
    title: string;
    outline: string[];
    targetKeywords: string[];
    estimatedLength: number;
    relevanceScore: number;
  }[];
  trendingTopics: string[];
  competitorAnalysis: {
    topic: string;
    competition: 'low' | 'medium' | 'high';
    opportunity: string;
  }[];
}
```

### **Speaking Engagement API**
```typescript
// GET /api/v1/speaking/portfolio
interface SpeakingEngagement {
  id: string;
  title: string;
  type: 'keynote' | 'workshop' | 'panel' | 'fireside-chat' | 'comedy';
  event: {
    name: string;
    organizer: string;
    date: string;
    location: string;
    attendees: number;
  };
  topics: string[];
  duration: number; // minutes
  materials: {
    slides?: string; // URL
    handouts?: string[]; // URLs
    video?: string; // URL
    audio?: string; // URL
  };
  feedback: {
    averageRating: number;
    totalResponses: number;
    testimonials: Testimonial[];
  };
  comedy: {
    hasComedyElements: boolean;
    humorStyle: string[];
    audienceReaction: 'excellent' | 'good' | 'moderate';
  };
}

// POST /api/v1/speaking/inquiry
interface SpeakingInquiryRequest {
  contactInfo: {
    name: string;
    email: string;
    organization: string;
    role: string;
  };
  event: {
    name: string;
    date: string;
    location: string;
    expectedAttendees: number;
    budget?: string;
  };
  preferences: {
    topics: string[];
    sessionType: 'keynote' | 'workshop' | 'panel';
    duration: number;
    includeComedy: boolean;
  };
  additionalInfo: string;
}
```

---

## 🔒 Authentication & Security API

### **Authentication API**
```typescript
// POST /api/v1/auth/token
interface AuthTokenRequest {
  grantType: 'client_credentials' | 'refresh_token';
  clientId: string;
  clientSecret?: string;
  refreshToken?: string;
  scope?: string[];
}

interface AuthTokenResponse {
  accessToken: string;
  tokenType: 'Bearer';
  expiresIn: number;
  refreshToken?: string;
  scope: string[];
}

// GET /api/v1/auth/validate
interface TokenValidationResponse {
  valid: boolean;
  claims: {
    sub: string;
    aud: string[];
    iss: string;
    exp: number;
    iat: number;
    scope: string[];
  };
  rateLimits: {
    remaining: number;
    resetTime: number;
  };
}
```

---

## 📈 Error Handling & Monitoring

### **Standard Error Response Format**
```typescript
interface ApiError {
  error: {
    code: string; // VALIDATION_ERROR, RATE_LIMIT_EXCEEDED, etc.
    message: string;
    details?: string;
    timestamp: string;
    traceId: string;
  };
  context?: {
    endpoint: string;
    method: string;
    userId?: string;
    requestId: string;
  };
}

// Common HTTP Status Codes
const statusCodes = {
  200: "OK",
  201: "Created",
  400: "Bad Request",
  401: "Unauthorized",
  403: "Forbidden",
  404: "Not Found",
  429: "Too Many Requests",
  500: "Internal Server Error",
  502: "Bad Gateway",
  503: "Service Unavailable"
};
```

### **Health Check API**
```typescript
// GET /api/v1/health
interface HealthCheckResponse {
  status: 'healthy' | 'degraded' | 'unhealthy';
  timestamp: string;
  services: {
    database: ServiceHealth;
    redis: ServiceHealth;
    aiServices: ServiceHealth;
    externalAPIs: ServiceHealth;
  };
  performance: {
    averageResponseTime: number;
    requestsPerMinute: number;
    errorRate: number;
    uptime: number;
  };
}

interface ServiceHealth {
  status: 'healthy' | 'degraded' | 'unhealthy';
  responseTime: number;
  lastChecked: string;
  error?: string;
}
```

---

## 📋 Rate Limiting & Caching

### **Rate Limiting Configuration**
```typescript
const rateLimits = {
  default: "100 requests per minute per IP",
  authenticated: "1000 requests per hour per user",
  ai_services: "50 requests per hour per IP",
  data_export: "10 requests per day per IP",
  contact_form: "3 submissions per day per IP"
};

const cachingStrategy = {
  static_content: "1 year with content hashing",
  professional_data: "6 hours with ETags",
  ai_responses: "24 hours with context hashing",
  analytics: "15 minutes with background refresh",
  health_checks: "30 seconds"
};
```

This comprehensive API specification provides the complete foundation for all backend services supporting the AI-powered portfolio website.
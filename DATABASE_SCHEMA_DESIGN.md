# 🗄️ Database Schema Design Document
## Complete Data Architecture for Ashish Tandon Portfolio

---

## 🏗️ Database Architecture Overview

### **Database Technology Stack**
```typescript
const databaseStack = {
  primary: "PlanetScale (MySQL) with Prisma ORM",
  caching: "Redis (Upstash) for session and API caching",
  search: "Meilisearch for full-text search capabilities",
  analytics: "ClickHouse for time-series analytics data",
  fileStorage: "Vercel Blob + AWS S3 for media assets",
  backup: "Automated daily backups with point-in-time recovery"
};
```

---

## 👤 User & Visitor Management

### **Visitors Table**
```sql
CREATE TABLE visitors (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  fingerprint VARCHAR(64) UNIQUE NOT NULL,
  ip_address VARCHAR(45),
  user_agent TEXT,
  
  -- Geographic Information
  country VARCHAR(2),
  region VARCHAR(100),
  city VARCHAR(100),
  timezone VARCHAR(50),
  
  -- Visit Tracking
  first_visit TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_visit TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  visit_count INT DEFAULT 1,
  total_time_spent INT DEFAULT 0, -- seconds
  
  -- Classification
  persona_type ENUM('corporate', 'academic', 'startup', 'student', 'organizer', 'unknown') DEFAULT 'unknown',
  confidence_score DECIMAL(3,2) DEFAULT 0.00,
  
  -- Preferences
  preferred_language VARCHAR(5) DEFAULT 'en',
  theme_preference ENUM('light', 'dark', 'auto') DEFAULT 'auto',
  animation_preference BOOLEAN DEFAULT TRUE,
  accessibility_preferences JSON,
  
  -- Engagement Metrics
  bounce_rate DECIMAL(4,2),
  average_session_duration INT,
  conversion_events JSON,
  
  -- Privacy & Compliance
  consent_given BOOLEAN DEFAULT FALSE,
  data_retention_expires TIMESTAMP,
  
  INDEX idx_fingerprint (fingerprint),
  INDEX idx_last_visit (last_visit),
  INDEX idx_persona (persona_type),
  INDEX idx_country (country)
);
```

### **Sessions Table**
```sql
CREATE TABLE sessions (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  visitor_id VARCHAR(36) NOT NULL,
  
  -- Session Timing
  started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  ended_at TIMESTAMP NULL,
  duration INT GENERATED ALWAYS AS (
    CASE 
      WHEN ended_at IS NOT NULL 
      THEN TIMESTAMPDIFF(SECOND, started_at, ended_at)
      ELSE NULL 
    END
  ) STORED,
  
  -- Engagement Metrics
  page_views INT DEFAULT 0,
  unique_pages INT DEFAULT 0,
  interactions INT DEFAULT 0,
  scroll_depth DECIMAL(4,2) DEFAULT 0.00,
  
  -- Referrer Information
  referrer_url TEXT,
  referrer_type ENUM('direct', 'search', 'social', 'referral', 'email') DEFAULT 'direct',
  utm_source VARCHAR(100),
  utm_medium VARCHAR(100),
  utm_campaign VARCHAR(100),
  utm_term VARCHAR(100),
  utm_content VARCHAR(100),
  
  -- Device Information
  device_type ENUM('desktop', 'tablet', 'mobile') DEFAULT 'desktop',
  browser VARCHAR(50),
  os VARCHAR(50),
  viewport_width INT,
  viewport_height INT,
  
  -- AI Interactions
  ai_features_used JSON,
  voice_interactions INT DEFAULT 0,
  translation_requests INT DEFAULT 0,
  chatbot_messages INT DEFAULT 0,
  
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE CASCADE,
  INDEX idx_visitor_id (visitor_id),
  INDEX idx_started_at (started_at),
  INDEX idx_referrer_type (referrer_type)
);
```

---

## 📊 Analytics & Engagement

### **Page Views Table**
```sql
CREATE TABLE page_views (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  visitor_id VARCHAR(36) NOT NULL,
  session_id VARCHAR(36) NOT NULL,
  
  -- Page Information
  page_path VARCHAR(500) NOT NULL,
  page_title VARCHAR(200),
  section_name VARCHAR(100),
  
  -- Timing
  viewed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  time_on_page INT, -- seconds
  scroll_depth DECIMAL(4,2) DEFAULT 0.00,
  
  -- Engagement
  interactions JSON, -- clicks, hovers, form interactions
  ai_interactions JSON, -- AI feature usage on this page
  
  -- Performance
  load_time INT, -- milliseconds
  first_contentful_paint INT,
  largest_contentful_paint INT,
  
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE CASCADE,
  FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE,
  INDEX idx_visitor_session (visitor_id, session_id),
  INDEX idx_page_path (page_path),
  INDEX idx_viewed_at (viewed_at)
);
```

### **Events Table**
```sql
CREATE TABLE events (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  visitor_id VARCHAR(36) NOT NULL,
  session_id VARCHAR(36),
  
  -- Event Details
  event_type VARCHAR(50) NOT NULL, -- click, scroll, form_submit, ai_interaction
  event_category VARCHAR(50), -- navigation, engagement, conversion
  event_action VARCHAR(100),
  event_label VARCHAR(200),
  event_value DECIMAL(10,2),
  
  -- Context
  page_path VARCHAR(500),
  element_id VARCHAR(100),
  element_class VARCHAR(100),
  
  -- Timing
  occurred_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  -- Additional Data
  metadata JSON,
  
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE CASCADE,
  FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE,
  INDEX idx_event_type (event_type),
  INDEX idx_occurred_at (occurred_at),
  INDEX idx_visitor_id (visitor_id)
);
```

---

## 🤖 AI Services & Caching

### **AI Cache Table**
```sql
CREATE TABLE ai_cache (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Cache Key Information
  content_hash VARCHAR(64) UNIQUE NOT NULL,
  prompt_hash VARCHAR(64) NOT NULL,
  service_name VARCHAR(50) NOT NULL, -- openai, claude, elevenlabs, etc.
  operation VARCHAR(50) NOT NULL, -- generate, translate, synthesize, etc.
  
  -- Cache Content
  request_data JSON NOT NULL,
  response_data JSON NOT NULL,
  
  -- Metadata
  language VARCHAR(5),
  content_type VARCHAR(50),
  context_type VARCHAR(50),
  
  -- Cache Management
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP NOT NULL,
  last_accessed TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  access_count INT DEFAULT 1,
  
  -- Quality Metrics
  confidence_score DECIMAL(4,2),
  processing_time INT, -- milliseconds
  token_count INT,
  cost_usd DECIMAL(8,4),
  
  INDEX idx_content_hash (content_hash),
  INDEX idx_service_operation (service_name, operation),
  INDEX idx_expires_at (expires_at),
  INDEX idx_last_accessed (last_accessed)
);
```

### **AI Interactions Table**
```sql
CREATE TABLE ai_interactions (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  visitor_id VARCHAR(36) NOT NULL,
  session_id VARCHAR(36),
  
  -- Interaction Details
  service_name VARCHAR(50) NOT NULL,
  operation VARCHAR(50) NOT NULL,
  input_text TEXT,
  output_text TEXT,
  
  -- Context
  page_section VARCHAR(100),
  user_intent VARCHAR(100),
  language VARCHAR(5) DEFAULT 'en',
  
  -- Quality Metrics
  processing_time INT, -- milliseconds
  confidence_score DECIMAL(4,2),
  user_satisfaction ENUM('positive', 'neutral', 'negative'),
  
  -- Timing
  requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  completed_at TIMESTAMP,
  
  -- Cost Tracking
  token_count INT,
  cost_usd DECIMAL(8,4),
  
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE CASCADE,
  INDEX idx_service_operation (service_name, operation),
  INDEX idx_requested_at (requested_at)
);
```

---

## 💼 Professional Data

### **Professional Profiles Table**
```sql
CREATE TABLE professional_profiles (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  profile_type ENUM('linkedin', 'github', 'credly', 'scholar') NOT NULL,
  
  -- Profile Data
  profile_data JSON NOT NULL,
  raw_data JSON, -- Original API response
  
  -- Metadata
  last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  next_refresh TIMESTAMP,
  refresh_interval INT DEFAULT 21600, -- 6 hours in seconds
  
  -- Status
  status ENUM('active', 'error', 'suspended') DEFAULT 'active',
  last_error TEXT,
  error_count INT DEFAULT 0,
  
  -- Analytics
  view_count INT DEFAULT 0,
  last_viewed TIMESTAMP,
  
  UNIQUE KEY uk_profile_type (profile_type),
  INDEX idx_last_updated (last_updated),
  INDEX idx_next_refresh (next_refresh)
);
```

### **Certifications Table**
```sql
CREATE TABLE certifications (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Certification Details
  name VARCHAR(200) NOT NULL,
  issuer VARCHAR(100) NOT NULL,
  certification_id VARCHAR(100),
  
  -- URLs and Verification
  credly_url TEXT,
  verification_url TEXT,
  badge_image_url TEXT,
  
  -- Dates
  issued_date DATE,
  expiration_date DATE,
  last_verified TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  -- Classification
  category ENUM('agile', 'product', 'change', 'cloud', 'coaching', 'academic') NOT NULL,
  skill_level ENUM('beginner', 'intermediate', 'advanced', 'expert') DEFAULT 'intermediate',
  
  -- Skills and Competencies
  skills JSON, -- Array of skills gained
  prerequisites JSON, -- Array of prerequisite certifications/skills
  
  -- Metadata
  description TEXT,
  hours_to_complete INT,
  cost_usd DECIMAL(8,2),
  difficulty_rating DECIMAL(2,1), -- 1.0 to 5.0
  industry_recognition ENUM('high', 'medium', 'low') DEFAULT 'medium',
  
  -- Status
  status ENUM('active', 'expired', 'pending', 'revoked') DEFAULT 'active',
  display_order INT DEFAULT 0,
  featured BOOLEAN DEFAULT FALSE,
  
  INDEX idx_category (category),
  INDEX idx_issued_date (issued_date),
  INDEX idx_status (status)
);
```

---

## 📝 Content Management

### **Blog Posts Table**
```sql
CREATE TABLE blog_posts (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Content
  title VARCHAR(300) NOT NULL,
  slug VARCHAR(200) UNIQUE NOT NULL,
  excerpt TEXT,
  content LONGTEXT, -- MDX format
  
  -- Metadata
  author VARCHAR(100) DEFAULT 'Ashish Tandon',
  category ENUM('agile', 'civic-tech', 'teaching', 'personal', 'tech', 'plants') NOT NULL,
  tags JSON,
  
  -- Publishing
  status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
  published_at TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  -- SEO
  meta_description TEXT,
  meta_keywords JSON,
  canonical_url TEXT,
  og_image_url TEXT,
  
  -- Reading Information
  reading_time_minutes INT,
  word_count INT,
  
  -- AI Features
  ai_generated_summary TEXT,
  ai_suggested_tags JSON,
  content_score DECIMAL(4,2), -- AI-assessed content quality
  
  -- Analytics
  view_count INT DEFAULT 0,
  unique_views INT DEFAULT 0,
  average_time_spent INT DEFAULT 0,
  engagement_score DECIMAL(4,2) DEFAULT 0.00,
  
  INDEX idx_slug (slug),
  INDEX idx_category (category),
  INDEX idx_status_published (status, published_at),
  INDEX idx_published_at (published_at),
  FULLTEXT idx_search (title, excerpt, content)
);
```

### **Speaking Engagements Table**
```sql
CREATE TABLE speaking_engagements (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Talk Details
  title VARCHAR(300) NOT NULL,
  description TEXT,
  type ENUM('keynote', 'workshop', 'panel', 'fireside-chat', 'comedy') NOT NULL,
  
  -- Event Information
  event_name VARCHAR(200),
  organizer VARCHAR(200),
  event_date DATE,
  location VARCHAR(200),
  venue VARCHAR(200),
  attendee_count INT,
  
  -- Content
  topics JSON, -- Array of topic strings
  duration_minutes INT,
  target_audience VARCHAR(200),
  
  -- Materials
  slides_url TEXT,
  video_url TEXT,
  audio_url TEXT,
  handouts_urls JSON,
  
  -- Feedback
  average_rating DECIMAL(3,2),
  total_ratings INT DEFAULT 0,
  testimonials JSON,
  
  -- Comedy Integration
  comedy_elements BOOLEAN DEFAULT FALSE,
  humor_style JSON, -- Array of humor styles used
  audience_reaction ENUM('excellent', 'good', 'moderate', 'poor'),
  
  -- Status
  status ENUM('upcoming', 'completed', 'cancelled') DEFAULT 'upcoming',
  featured BOOLEAN DEFAULT FALSE,
  
  -- Metadata
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_event_date (event_date),
  INDEX idx_type (type),
  INDEX idx_status (status)
);
```

---

## 🏠 Home Lab & IoT Data

### **Home Assistant Entities Table**
```sql
CREATE TABLE ha_entities (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  entity_id VARCHAR(100) UNIQUE NOT NULL,
  
  -- Entity Information
  domain VARCHAR(50) NOT NULL, -- light, switch, sensor, automation, etc.
  device_class VARCHAR(50),
  friendly_name VARCHAR(200),
  
  -- Configuration
  unit_of_measurement VARCHAR(20),
  device_info JSON,
  attributes JSON,
  
  -- Status
  state VARCHAR(100),
  last_changed TIMESTAMP,
  last_updated TIMESTAMP,
  
  -- Categories for Display
  display_category ENUM('lights', 'climate', 'security', 'entertainment', 'plants', 'monitoring') DEFAULT 'monitoring',
  display_order INT DEFAULT 0,
  show_in_dashboard BOOLEAN DEFAULT FALSE,
  
  -- Privacy
  public_safe BOOLEAN DEFAULT FALSE, -- Can be shown publicly
  
  INDEX idx_entity_id (entity_id),
  INDEX idx_domain (domain),
  INDEX idx_display_category (display_category)
);
```

### **Plant Monitoring Table**
```sql
CREATE TABLE plants (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Plant Information
  name VARCHAR(200) NOT NULL,
  species VARCHAR(200),
  nickname VARCHAR(200),
  location VARCHAR(100),
  
  -- Care Information
  acquired_date DATE,
  care_difficulty ENUM('easy', 'moderate', 'difficult') DEFAULT 'moderate',
  care_philosophy TEXT,
  life_lessons JSON, -- Array of lesson strings
  
  -- Sensor Integration
  soil_moisture_entity VARCHAR(100),
  light_level_entity VARCHAR(100),
  temperature_entity VARCHAR(100),
  humidity_entity VARCHAR(100),
  
  -- Health Tracking
  health_score DECIMAL(3,1) DEFAULT 5.0, -- 1.0 to 10.0
  last_health_check TIMESTAMP,
  
  -- Care Schedule
  watering_frequency INT, -- days between watering
  last_watered DATE,
  next_watering_due DATE,
  fertilizer_schedule JSON,
  
  -- Media
  photos JSON, -- Array of photo URLs with timestamps
  timelapse_videos JSON,
  
  -- Status
  status ENUM('healthy', 'needs_attention', 'sick', 'deceased') DEFAULT 'healthy',
  featured BOOLEAN DEFAULT FALSE,
  
  -- Metadata
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  
  INDEX idx_status (status),
  INDEX idx_next_watering (next_watering_due)
);
```

---

## 🎯 Projects & Portfolio

### **Projects Table**
```sql
CREATE TABLE projects (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Project Information
  name VARCHAR(200) NOT NULL,
  slug VARCHAR(200) UNIQUE NOT NULL,
  description TEXT,
  long_description LONGTEXT,
  
  -- Classification
  type ENUM('web-app', 'mobile-app', 'research', 'consultation', 'teaching') NOT NULL,
  category ENUM('civic-tech', 'fintech', 'education', 'automation', 'consulting') NOT NULL,
  
  -- Status and Dates
  status ENUM('planning', 'development', 'launched', 'maintenance', 'archived') DEFAULT 'planning',
  start_date DATE,
  launch_date DATE,
  last_updated DATE,
  
  -- URLs and Links
  website_url TEXT,
  github_url TEXT,
  demo_url TEXT,
  app_store_url TEXT,
  play_store_url TEXT,
  
  -- Technology Stack
  technologies JSON, -- Array of technologies used
  programming_languages JSON,
  frameworks JSON,
  databases JSON,
  
  -- Metrics and Analytics
  users_count INT DEFAULT 0,
  active_users INT DEFAULT 0,
  revenue_usd DECIMAL(12,2) DEFAULT 0.00,
  
  -- Media
  logo_url TEXT,
  screenshots JSON, -- Array of screenshot URLs
  videos JSON, -- Array of video URLs
  
  -- Features
  key_features JSON,
  ai_features JSON,
  
  -- Recognition
  awards JSON, -- Array of awards/recognition
  press_mentions JSON,
  
  -- Display
  featured BOOLEAN DEFAULT FALSE,
  display_order INT DEFAULT 0,
  
  INDEX idx_slug (slug),
  INDEX idx_status (status),
  INDEX idx_category (category),
  INDEX idx_featured (featured)
);
```

### **Project Metrics Table**
```sql
CREATE TABLE project_metrics (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  project_id VARCHAR(36) NOT NULL,
  
  -- Metric Information
  metric_name VARCHAR(100) NOT NULL, -- users, revenue, downloads, etc.
  metric_value DECIMAL(15,2) NOT NULL,
  metric_unit VARCHAR(20), -- usd, count, percentage, etc.
  
  -- Time Series
  recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  period_type ENUM('daily', 'weekly', 'monthly', 'yearly') DEFAULT 'daily',
  
  -- Context
  source VARCHAR(100), -- analytics, stripe, app_store, etc.
  
  FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE,
  UNIQUE KEY uk_project_metric_time (project_id, metric_name, recorded_at),
  INDEX idx_project_metric (project_id, metric_name),
  INDEX idx_recorded_at (recorded_at)
);
```

---

## 📧 Communications & Inquiries

### **Contact Inquiries Table**
```sql
CREATE TABLE contact_inquiries (
  id VARCHAR(36) PRIMARY KEY DEFAULT (UUID()),
  
  -- Contact Information
  name VARCHAR(200) NOT NULL,
  email VARCHAR(255) NOT NULL,
  organization VARCHAR(200),
  role VARCHAR(100),
  phone VARCHAR(50),
  
  -- Inquiry Details
  inquiry_type ENUM('speaking', 'teaching', 'consulting', 'collaboration', 'general') NOT NULL,
  subject VARCHAR(300),
  message TEXT NOT NULL,
  
  -- AI Classification
  ai_intent VARCHAR(100), -- AI-determined intent
  ai_urgency ENUM('low', 'medium', 'high') DEFAULT 'medium',
  ai_sentiment ENUM('positive', 'neutral', 'negative') DEFAULT 'neutral',
  ai_summary TEXT, -- AI-generated summary
  
  -- Context
  referrer_source VARCHAR(100),
  visitor_id VARCHAR(36),
  
  -- Status and Workflow
  status ENUM('new', 'acknowledged', 'in_progress', 'responded', 'closed') DEFAULT 'new',
  priority ENUM('low', 'medium', 'high', 'urgent') DEFAULT 'medium',
  assigned_to VARCHAR(100),
  
  -- Timestamps
  submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  acknowledged_at TIMESTAMP,
  responded_at TIMESTAMP,
  closed_at TIMESTAMP,
  
  -- Follow-up
  follow_up_required BOOLEAN DEFAULT TRUE,
  next_follow_up TIMESTAMP,
  
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE SET NULL,
  INDEX idx_inquiry_type (inquiry_type),
  INDEX idx_status (status),
  INDEX idx_submitted_at (submitted_at)
);
```

---

## 🔍 Search & Content Discovery

### **Search Queries Table**
```sql
CREATE TABLE search_queries (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  visitor_id VARCHAR(36),
  session_id VARCHAR(36),
  
  -- Query Information
  query_text VARCHAR(500) NOT NULL,
  query_language VARCHAR(5) DEFAULT 'en',
  
  -- Results
  results_count INT DEFAULT 0,
  results_data JSON, -- Array of result objects
  
  -- User Behavior
  clicked_result_id VARCHAR(100),
  clicked_result_position INT,
  time_to_click INT, -- milliseconds
  
  -- AI Enhancement
  ai_expanded_query VARCHAR(500), -- AI-enhanced version of query
  ai_suggested_terms JSON, -- Alternative search suggestions
  
  -- Timing
  searched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (visitor_id) REFERENCES visitors(id) ON DELETE SET NULL,
  INDEX idx_query_text (query_text),
  INDEX idx_searched_at (searched_at),
  FULLTEXT idx_search (query_text)
);
```

This comprehensive database schema provides the complete data foundation for all features of the AI-powered portfolio website, with proper indexing, relationships, and scalability considerations.
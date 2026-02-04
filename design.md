# Design Document: Snarky Sentinel

## Overview

Snarky Sentinel is a cross-platform focus assistant that combines behavioral monitoring, AI-generated feedback, and gamification to help users maintain productivity. The system consists of three main components: a cross-browser extension for web monitoring, a mobile application for app blocking, and a cloud-based AI commentary engine that provides contextual, sarcastic feedback.

The architecture follows a distributed design with local data processing for privacy and cloud synchronization for cross-platform consistency. The system leverages WebExtensions API (Manifest V3) for browser compatibility, native mobile APIs (iOS Screen Time API and Android AccessibilityService) for app blocking, and OpenAI's GPT-4 API for generating contextual commentary with content moderation.

Key design principles include privacy-first data handling, real-time performance requirements, cross-platform consistency, and user-customizable behavior modification through gamification and AI-generated feedback.

## Architecture

The system follows a microservices architecture with the following high-level components:

```mermaid
graph TB
    subgraph "Browser Environment"
        BE[Browser Extension]
        FB1[Focus Buddy UI]
        WM[Waste Meter]
        TM[Tab Monitor]
        SC[Site Classifier]
        CS[Content Script]
    end
    
    subgraph "Mobile Environment"
        MA[Mobile App]
        AB[App Blocker]
        FB2[Focus Buddy UI]
        UM[Usage Monitor]
        FSM[Focus Session Manager]
        NS[Notification Service]
    end
    
    subgraph "Cloud Services"
        API[Sync API Gateway]
        AI[AI Commentary Engine]
        MOD[Content Moderation]
        CACHE[Comment Cache]
        AUTH[Authentication Service]
    end
    
    subgraph "Data Layer"
        DB[(User Data Store)]
        REDIS[(Redis Cache)]
        QUEUE[Message Queue]
    end
    
    subgraph "Local Storage"
        LS1[Browser Storage]
        LS2[Mobile Storage]
    end
    
    BE --> LS1
    BE --> API
    MA --> LS2
    MA --> API
    API --> DB
    API --> AI
    AI --> MOD
    AI --> CACHE
    AI --> REDIS
    API --> QUEUE
    AUTH --> DB
    
    TM --> BE
    SC --> BE
    CS --> BE
    FB1 --> BE
    WM --> BE
    FB2 --> MA
    AB --> MA
    UM --> MA
    FSM --> MA
    NS --> MA
```

### Component Responsibilities

- **Browser Extension**: Monitors tab activity, detects non-work sites, displays Focus Buddy and Waste Meter, manages local data storage
- **Mobile App**: Blocks distracting apps using platform-specific APIs, maintains focus sessions, provides native UI components
- **AI Commentary Engine**: Generates context-aware sarcastic comments using GPT-4 with multi-layer content moderation
- **Sync API Gateway**: Maintains data consistency across platforms with conflict resolution and offline support
- **Focus Buddy**: Persistent UI element showing streaks, celebrations, and providing motivation across all platforms
- **Waste Meter**: Specialized tracking for YouTube Shorts and similar short-form content with threshold warnings

## Components and Interfaces

### Browser Extension Component

The browser extension uses the WebExtensions API (Manifest V3) for cross-platform compatibility across Chrome, Firefox, Safari, and Edge browsers. Based on current research, Manifest V3 provides consistent Promise-based APIs across all major browsers as of 2024.

**Core Modules:**

**Tab Monitor Module:**
- Tracks active tabs and URL changes using `chrome.tabs` API
- Implements real-time monitoring with 2-second detection requirement
- Handles tab switching, URL updates, window focus changes, and new tab creation
- Uses event-driven architecture with `chrome.tabs.onActivated` and `chrome.tabs.onUpdated`

**Site Classifier Module:**
- Determines if visited sites are work-related or distracting using pattern matching
- Implements machine learning-based categorization with user-defined custom rules
- Supports regex patterns, domain matching, and URL path analysis
- Maintains local classification cache for performance optimization

**Focus Tracker Module:**
- Maintains current focus streak and 30-day historical data
- Implements streak break detection with configurable sensitivity
- Handles milestone celebrations (1h, 2h, 4h, 8h) with animations
- Stores data locally using `chrome.storage.local` for privacy

**UI Controller Module:**
- Manages Focus Buddy display positioning and visibility
- Handles Waste Meter integration with real-time updates
- Provides milestone celebrations and notification system
- Implements responsive design for different screen sizes

**Content Script Module:**
- Injects Focus Buddy UI into web pages
- Handles DOM manipulation for persistent UI elements
- Manages communication with background script
- Implements site-specific UI adaptations

**Key Interfaces:**
```typescript
interface TabMonitor {
  onTabActivated(tabId: number): void;
  onTabUpdated(tabId: number, url: string, changeInfo: chrome.tabs.TabChangeInfo): void;
  onTabCreated(tab: chrome.tabs.Tab): void;
  onTabRemoved(tabId: number): void;
  getCurrentTab(): Promise<chrome.tabs.Tab>;
  getAllTabs(): Promise<chrome.tabs.Tab[]>;
  startMonitoring(): void;
  stopMonitoring(): void;
  getTabHistory(timeRange: TimeRange): TabVisit[];
}

interface SiteClassifier {
  classifySite(url: string): Promise<SiteCategory>;
  isWorkSite(url: string): boolean;
  isShortFormContent(url: string): boolean;
  addCustomRule(pattern: string, category: SiteCategory): void;
  removeCustomRule(ruleId: string): void;
  getCustomRules(): SiteRule[];
  updateClassificationCache(url: string, category: SiteCategory): void;
  getClassificationConfidence(url: string): number;
}

interface FocusTracker {
  getCurrentStreak(): Duration;
  startStreak(): void;
  breakStreak(reason?: string): void;
  pauseStreak(): void;
  resumeStreak(): void;
  getStreakHistory(days: number): StreakData[];
  celebrateMilestone(duration: Duration): void;
  getMilestones(): Milestone[];
  getProductivityScore(timeRange: TimeRange): number;
}

interface WasteMeter {
  startTracking(siteUrl: string, platform: ShortFormPlatform): void;
  stopTracking(): Duration;
  getCurrentWasteTime(): Duration;
  getDailySummary(date?: Date): WasteSummary;
  getWeeklySummary(weekStart?: Date): WasteSummary;
  setThreshold(platform: ShortFormPlatform, threshold: Duration): void;
  getThresholds(): Map<ShortFormPlatform, Duration>;
  checkThresholds(): ThresholdAlert[];
  exportData(format: 'json' | 'csv'): string;
}
```

**Browser API Integration:**
- Uses `chrome.tabs.onActivated` and `chrome.tabs.onUpdated` for tab monitoring
- Leverages `chrome.storage.local` for privacy-focused local data storage
- Implements `chrome.runtime.onMessage` for internal component communication
- Uses `chrome.alarms` API for periodic sync and cleanup operations
- Integrates `chrome.notifications` for milestone celebrations and warnings

### Mobile App Component

The mobile component provides app blocking functionality using platform-specific APIs. Research shows iOS Screen Time API (DeviceActivity, FamilyControls, ManagedSettings) and Android AccessibilityService are the primary approaches for app blocking in 2024.

**Platform-Specific Implementation:**

**iOS Implementation:**
- Uses Screen Time API frameworks: DeviceActivity, FamilyControls, ManagedSettings
- Implements DeviceActivityMonitor for real-time usage tracking
- Uses ManagedSettings for enterprise-grade app blocking enforcement
- Integrates with App Intents for Siri shortcuts and automation
- Handles iOS token management issues with robust error recovery

**Android Implementation:**
- Uses AccessibilityService for app launch detection and blocking
- Implements DevicePolicyManager for enterprise-grade app control (when available)
- Uses UsageStatsManager for detailed usage analytics
- Provides overlay UI for blocking notifications and emergency override
- Handles Android 13+ sideloading restrictions for accessibility services

**Core Modules:**

**App Blocker Module:**
- Prevents access to configured distracting apps during focus sessions
- Provides emergency override mechanism with configurable time limits
- Supports scheduled blocking with custom time ranges and days
- Implements whitelist/blacklist management with app categories

**Focus Session Manager Module:**
- Handles focus mode activation, deactivation, and pause/resume
- Manages session timers with break periods and productivity tracking
- Coordinates with browser extension for unified cross-platform sessions
- Implements session templates and recurring focus schedules

**Usage Monitor Module:**
- Tracks app usage patterns with detailed analytics
- Generates usage reports with trends and insights
- Detects usage anomalies and provides behavioral recommendations
- Implements privacy-focused local data processing

**Sync Manager Module:**
- Coordinates data synchronization with cloud services
- Handles offline scenarios with queue-based sync and conflict resolution
- Manages incremental sync for bandwidth optimization
- Implements end-to-end encryption for sensitive data

**Notification Service Module:**
- Manages focus reminders and milestone celebrations
- Implements smart notification scheduling based on user patterns
- Provides haptic feedback for iOS and vibration patterns for Android
- Handles notification permissions and user preferences

**Key Interfaces:**
```typescript
interface AppBlocker {
  blockApps(appIds: string[]): Promise<void>;
  unblockApps(appIds: string[]): Promise<void>;
  isAppBlocked(appId: string): boolean;
  setEmergencyOverride(duration: Duration, reason?: string): Promise<void>;
  clearEmergencyOverride(): Promise<void>;
  getBlockedApps(): string[];
  getAvailableApps(): AppInfo[];
  setScheduledBlocking(schedule: BlockingSchedule): Promise<void>;
  getBlockingSchedules(): BlockingSchedule[];
}

interface FocusSessionManager {
  startFocusSession(config: FocusSessionConfig): Promise<void>;
  endFocusSession(): Promise<FocusSessionResult>;
  getCurrentSession(): FocusSession | null;
  pauseSession(reason?: string): Promise<void>;
  resumeSession(): Promise<void>;
  getSessionHistory(timeRange: TimeRange): FocusSession[];
  createSessionTemplate(template: SessionTemplate): Promise<string>;
  getSessionTemplates(): SessionTemplate[];
  scheduleRecurringSession(schedule: RecurringSchedule): Promise<void>;
}

interface UsageMonitor {
  getAppUsage(timeRange: TimeRange): AppUsageData[];
  getFocusMetrics(timeRange: TimeRange): FocusMetrics;
  generateUsageReport(type: 'daily' | 'weekly' | 'monthly'): UsageReport;
  detectUsageAnomalies(): UsageAnomaly[];
  getProductivityTrends(): ProductivityTrend[];
  exportUsageData(format: 'json' | 'csv'): string;
}

interface SyncManager {
  syncToCloud(): Promise<SyncResult>;
  syncFromCloud(): Promise<SyncResult>;
  handleConflict(localData: any, remoteData: any): any;
  queueOfflineChanges(changes: Change[]): void;
  getQueuedChanges(): Change[];
  clearSyncQueue(): void;
  getLastSyncTime(): Date | null;
  forceSyncNow(): Promise<SyncResult>;
}
```

### AI Commentary Engine

The AI Commentary Engine generates contextual, sarcastic feedback using OpenAI's GPT-4 API with careful prompt engineering and multi-layer content moderation. Research shows OpenAI's moderation API has been enhanced with multimodal capabilities in 2024.

**Core Features:**
- Context-aware comment generation based on visited site, time, user patterns, and historical behavior
- Tone management with three levels: mild, moderate, and savage sarcasm
- Comment deduplication using Redis cache to avoid repetitive feedback within 24 hours
- Rate limiting to prevent comment fatigue (max 1 comment per 5 minutes, configurable)
- Multi-layer content moderation using OpenAI's Moderation API and custom filters

**Implementation Approach:**
- Uses OpenAI GPT-4 API with custom system prompts for consistent sarcastic tone
- Implements Redis-based caching with TTL for comment deduplication
- Includes fallback comment database for offline scenarios and API failures
- Applies multi-layer content filtering: OpenAI Moderation API + custom word filters
- Uses prompt engineering techniques for consistent tone, style, and length constraints

**Prompt Engineering Strategy:**
```typescript
const SYSTEM_PROMPTS = {
  mild: `You are a witty but gentle productivity assistant. Generate brief, mildly sarcastic comments about visiting non-work websites. Keep it light and motivational. Be clever but not mean. Maximum 20 words. Reference the specific website when possible.`,
  
  moderate: `You are a sarcastic productivity coach with sharp wit. Generate clever, moderately sarcastic comments about procrastination. Be witty and pointed but not offensive. Maximum 25 words. Make specific references to the website or activity.`,
  
  savage: `You are a brutally honest productivity assistant with cutting wit. Generate sharp, sarcastic comments about time-wasting. Be clever and cutting but never offensive or personal. Maximum 30 words. Reference specific aspects of the website or activity.`
};

const CONTEXT_TEMPLATE = `
Website: {siteName} ({siteUrl})
Category: {siteCategory}
Time: {timeOfDay}
Current streak: {currentStreak}
Recent pattern: {recentBehavior}
User preferences: {userPreferences}
Previous comments for this site: {previousComments}
`;
```

**Content Moderation Pipeline:**
1. **Pre-generation filtering**: Check context for sensitive topics
2. **GPT-4 generation**: Generate comment with tone-specific prompt
3. **OpenAI Moderation API**: Check for policy violations
4. **Custom content filters**: Check for inappropriate language patterns
5. **Fallback system**: Use pre-approved comments if moderation fails
6. **User reporting**: Allow users to report inappropriate comments

**Key Interfaces:**
```typescript
interface CommentaryEngine {
  generateComment(context: BrowsingContext): Promise<string>;
  getCachedComment(siteUrl: string, contextHash: string): string | null;
  setCachedComment(siteUrl: string, contextHash: string, comment: string): void;
  reportInappropriateComment(comment: string, reason: string): Promise<void>;
  setToneLevel(level: 'mild' | 'moderate' | 'savage'): void;
  getToneLevel(): 'mild' | 'moderate' | 'savage';
  getCommentHistory(timeRange: TimeRange): CommentHistory[];
  regenerateComment(context: BrowsingContext): Promise<string>;
}

interface BrowsingContext {
  siteUrl: string;
  siteName: string;
  siteCategory: SiteCategory;
  timeOfDay: TimeOfDay;
  dayOfWeek: DayOfWeek;
  currentStreak: Duration;
  streakBreakCount: number;
  recentBehavior: BehaviorPattern[];
  userPreferences: UserPreferences;
  previousComments: CommentHistory[];
  sessionDuration: Duration;
  wasteTimeToday: Duration;
}

interface ContentModerator {
  moderateContent(text: string): Promise<ModerationResult>;
  isContentAppropriate(text: string): boolean;
  getFallbackComment(context: BrowsingContext): string;
  reportModerationFailure(text: string, reason: string): Promise<void>;
  updateModerationRules(rules: ModerationRule[]): void;
  getModerationStats(): ModerationStats;
}
```

### Focus Buddy UI Component

The Focus Buddy is a persistent UI element that appears across all platforms, providing real-time feedback and streak visualization with consistent design and behavior.

**Design Principles:**
- Minimal, non-intrusive design that doesn't interfere with work
- Consistent appearance across browser and mobile platforms
- Animated celebrations for milestone achievements with haptic feedback
- Contextual positioning based on platform constraints and user preferences
- Full accessibility compliance with WCAG 2.1 AA standards

**Key Features:**
- Real-time streak counter with smooth CSS animations and transitions
- Milestone celebration system with customizable achievements and rewards
- Historical streak visualization with 30-day trend charts
- Motivational messages during streak breaks with personalized encouragement
- Customizable positioning, themes, and appearance options

**Implementation Details:**
- Uses CSS-in-JS for consistent styling across platforms
- Implements React components for browser extension with TypeScript
- Uses native UI components (SwiftUI/UIKit for iOS, Jetpack Compose for Android)
- Supports automatic dark/light theme adaptation based on system preferences
- Includes haptic feedback on mobile and visual feedback on desktop

**Positioning Strategy:**
- Browser: Floating overlay with drag-and-drop positioning
- Mobile: Status bar integration or floating bubble (user configurable)
- Adaptive positioning to avoid interfering with important UI elements
- Collision detection with other UI elements

**Key Interfaces:**
```typescript
interface FocusBuddy {
  updateStreak(duration: Duration): void;
  celebrateMilestone(milestone: Milestone): void;
  showBreakMessage(encouragement: string, duration?: Duration): void;
  setPosition(position: Position): void;
  setTheme(theme: 'light' | 'dark' | 'auto'): void;
  setSize(size: 'small' | 'medium' | 'large'): void;
  hide(): void;
  show(): void;
  isVisible(): boolean;
  getPosition(): Position;
  animateToPosition(position: Position, duration?: Duration): Promise<void>;
}

interface Milestone {
  id: string;
  duration: Duration;
  title: string;
  message: string;
  animation: AnimationType;
  reward?: Reward;
  unlocked: boolean;
  unlockedAt?: Date;
}

interface Position {
  x: number;
  y: number;
  anchor: 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right' | 'center';
  offset: { x: number; y: number };
}
```

### Waste Meter Component

Specialized component for tracking time spent on YouTube Shorts and similar short-form content platforms with intelligent detection and comprehensive analytics.

**Tracking Capabilities:**
- Automatic detection of YouTube Shorts URLs and similar platforms using pattern matching
- Real-time time accumulation with millisecond precision and visual progress indicators
- Daily and weekly summary generation with trend analysis and insights
- Threshold-based warning system with customizable limits and escalation
- Integration with Focus Buddy for streak impact calculation and motivation

**Supported Platforms:**
- YouTube Shorts (youtube.com/shorts/*)
- TikTok web version (tiktok.com/@*/video/*)
- Instagram Reels web version (instagram.com/reel/*)
- Twitter/X short videos (twitter.com/*/status/* with video)
- Extensible pattern matching system for new platforms

**Detection Algorithm:**
- URL pattern matching with regex and domain analysis
- DOM inspection for video elements and short-form content indicators
- Machine learning-based content classification for edge cases
- User feedback integration for improving detection accuracy

**Key Features:**
- Real-time tracking with visual progress bars and time displays
- Gamification elements: badges for reduced usage, streak rewards
- Export functionality for usage reports in multiple formats
- Integration with calendar apps for time blocking
- Predictive analytics for usage pattern recognition

**Key Interfaces:**
```typescript
interface WasteMeter {
  startTracking(platform: ShortFormPlatform, metadata?: TrackingMetadata): void;
  stopTracking(): Duration;
  getCurrentSession(): WasteSession | null;
  getDailySummary(date?: Date): WasteSummary;
  getWeeklySummary(weekStart?: Date): WasteSummary;
  getMonthlySummary(month?: Date): WasteSummary;
  setThreshold(platform: ShortFormPlatform, threshold: Duration): void;
  getThresholds(): Map<ShortFormPlatform, Duration>;
  getThresholdAlerts(): ThresholdAlert[];
  addCustomPlatform(pattern: string, name: string): void;
  getCustomPlatforms(): CustomPlatform[];
  exportData(format: 'json' | 'csv' | 'pdf', timeRange?: TimeRange): string;
  getPredictiveInsights(): PredictiveInsight[];
}

interface WasteSession {
  sessionId: string;
  platform: ShortFormPlatform;
  startTime: Date;
  endTime?: Date;
  duration: Duration;
  url: string;
  contentType: 'shorts' | 'reels' | 'tiktok' | 'stories' | 'other';
  metadata: TrackingMetadata;
  streakImpact: boolean;
}

interface WasteSummary {
  totalTime: Duration;
  sessionCount: number;
  averageSessionLength: Duration;
  longestSession: Duration;
  platformBreakdown: Map<ShortFormPlatform, Duration>;
  trend: 'increasing' | 'decreasing' | 'stable';
  trendPercentage: number;
  comparisonPeriod: WasteSummary | null;
  insights: string[];
  recommendations: string[];
}

interface ThresholdAlert {
  platform: ShortFormPlatform;
  threshold: Duration;
  currentTime: Duration;
  percentageExceeded: number;
  alertLevel: 'warning' | 'critical';
  message: string;
  suggestedActions: string[];
}
```

## Data Models

### User Profile and Preferences
```typescript
interface UserProfile {
  userId: string;
  email: string;
  displayName?: string;
  preferences: UserPreferences;
  focusGoals: FocusGoal[];
  customSiteRules: SiteRule[];
  blockedApps: string[];
  createdAt: Date;
  lastSyncAt: Date;
  lastActiveAt: Date;
  subscriptionTier: 'free' | 'premium' | 'enterprise';
  subscriptionExpiresAt?: Date;
  timezone: string;
  locale: string;
}

interface UserPreferences {
  // AI Commentary Settings
  commentaryEnabled: boolean;
  commentaryTone: 'mild' | 'moderate' | 'savage';
  commentaryFrequency: 'low' | 'medium' | 'high';
  commentaryLanguage: string;
  
  // Focus Buddy Settings
  focusBuddyEnabled: boolean;
  focusBuddyPosition: Position;
  focusBuddyTheme: 'light' | 'dark' | 'auto';
  focusBuddySize: 'small' | 'medium' | 'large';
  focusBuddyAnimations: boolean;
  
  // Waste Meter Settings
  wasteMeterEnabled: boolean;
  wasteMeterThresholds: Map<ShortFormPlatform, Duration>;
  wasteMeterWarnings: boolean;
  
  // Notification Settings
  notificationsEnabled: boolean;
  milestoneNotifications: boolean;
  thresholdWarnings: boolean;
  breakReminders: boolean;
  
  // Privacy and Sync Settings
  syncEnabled: boolean;
  privacyMode: boolean;
  dataRetentionDays: number;
  
  // Advanced Settings
  autoStartFocus: boolean;
  smartBreakSuggestions: boolean;
  productivityInsights: boolean;
  weeklyReports: boolean;
}

interface FocusGoal {
  goalId: string;
  name: string;
  description?: string;
  targetDuration: Duration;
  dailyTarget: boolean;
  weeklyTarget: boolean;
  monthlyTarget: boolean;
  createdAt: Date;
  isActive: boolean;
  progress: GoalProgress;
  rewards: Reward[];
}

interface GoalProgress {
  currentStreak: number;
  longestStreak: number;
  totalFocusTime: Duration;
  achievementRate: number;
  lastAchievedAt?: Date;
}
```

### Focus and Session Data
```typescript
interface FocusStreak {
  streakId: string;
  userId: string;
  startTime: Date;
  endTime: Date | null;
  duration: Duration;
  platform: 'browser' | 'mobile' | 'unified';
  breakReason?: string;
  breakType: 'manual' | 'automatic' | 'distraction';
  milestonesAchieved: Milestone[];
  sitesVisited: SiteVisit[];
  productivity: number; // 0-100 score
  quality: 'excellent' | 'good' | 'fair' | 'poor';
}

interface FocusSession {
  sessionId: string;
  userId: string;
  startTime: Date;
  endTime: Date | null;
  platform: 'browser' | 'mobile';
  sessionType: 'work' | 'study' | 'creative' | 'custom';
  sitesVisited: SiteVisit[];
  appsBlocked: string[];
  commentsGenerated: number;
  wasteTimeAccumulated: Duration;
  productivity: number; // 0-100 score
  distractionCount: number;
  focusScore: number;
  notes?: string;
}

interface SiteVisit {
  visitId: string;
  url: string;
  siteName: string;
  category: SiteCategory;
  visitTime: Date;
  duration: Duration;
  commentGenerated?: string;
  wasteTimeContribution: Duration;
  productivityImpact: number;
  isDistraction: boolean;
  userRating?: number; // 1-5 stars
}

enum SiteCategory {
  WORK = 'work',
  SOCIAL_MEDIA = 'social_media',
  ENTERTAINMENT = 'entertainment',
  NEWS = 'news',
  SHOPPING = 'shopping',
  EDUCATION = 'education',
  SHORT_FORM_CONTENT = 'short_form_content',
  PRODUCTIVITY = 'productivity',
  COMMUNICATION = 'communication',
  RESEARCH = 'research',
  UNKNOWN = 'unknown'
}

interface SiteRule {
  ruleId: string;
  pattern: string;
  category: SiteCategory;
  isRegex: boolean;
  isActive: boolean;
  createdAt: Date;
  lastUsedAt?: Date;
  confidence: number;
  userDefined: boolean;
}
```

### Synchronization and Cloud Data
```typescript
interface SyncPayload {
  userId: string;
  timestamp: Date;
  platform: 'browser' | 'mobile';
  version: number;
  changes: SyncChange[];
  checksum: string;
  encryptionKey?: string;
}

interface SyncChange {
  changeId: string;
  type: 'focus_streak' | 'preferences' | 'site_rules' | 'app_blocks' | 'goals';
  operation: 'create' | 'update' | 'delete';
  data: any;
  timestamp: Date;
  conflictResolution?: 'client_wins' | 'server_wins' | 'merge';
}

interface SyncResult {
  success: boolean;
  conflicts: SyncConflict[];
  appliedChanges: number;
  errors: SyncError[];
  nextSyncAt?: Date;
  syncDuration: Duration;
}

interface SyncConflict {
  conflictId: string;
  type: string;
  localData: any;
  remoteData: any;
  resolution: 'pending' | 'resolved';
  resolvedData?: any;
  resolvedAt?: Date;
}
```

### AI Commentary and Analytics Data
```typescript
interface CommentCache {
  cacheId: string;
  siteUrl: string;
  contextHash: string;
  comment: string;
  generatedAt: Date;
  expiresAt: Date;
  toneLevel: 'mild' | 'moderate' | 'savage';
  context: BrowsingContext;
  userRating?: number;
  reportCount: number;
}

interface CommentGeneration {
  requestId: string;
  userId: string;
  context: BrowsingContext;
  generatedComment: string;
  moderationResult: ModerationResult;
  responseTime: number;
  timestamp: Date;
  fallbackUsed: boolean;
  userFeedback?: 'helpful' | 'not_helpful' | 'inappropriate';
}

interface ModerationResult {
  flagged: boolean;
  categories: string[];
  categoryScores: Map<string, number>;
  action: 'allow' | 'block' | 'fallback';
  confidence: number;
  reviewRequired: boolean;
}

interface AnalyticsEvent {
  eventId: string;
  userId: string;
  eventType: string;
  eventData: any;
  timestamp: Date;
  platform: 'browser' | 'mobile';
  sessionId?: string;
  metadata: Map<string, any>;
}
```
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following correctness properties ensure the system behaves correctly across all valid inputs and scenarios:

### Browser Extension Properties

**Property 1: Real-time tab monitoring completeness**
*For any* sequence of tab activations and URL changes, the Browser Extension should track all activities without missing any events
**Validates: Requirements 1.1**

**Property 2: Non-work site detection performance**
*For any* visit to a non-work site, the Browser Extension should detect the visit within 2 seconds of the URL change
**Validates: Requirements 1.2**

**Property 3: Cross-browser compatibility**
*For any* supported browser (Chrome, Firefox, Safari, Edge), the Browser Extension should provide identical functionality and behavior
**Validates: Requirements 1.3**

**Property 4: Automatic initialization**
*For any* browser startup, the Browser Extension should initialize and begin monitoring immediately without user intervention
**Validates: Requirements 1.4**

**Property 5: Local data storage privacy**
*For any* browsing session, all browsing history and user data should be stored locally and never transmitted to external servers without explicit user consent
**Validates: Requirements 1.5**

### AI Commentary Engine Properties

**Property 6: Comment generation performance**
*For any* visit to a non-work site, the AI Commentary Engine should generate a context-aware comment within 3 seconds
**Validates: Requirements 2.1**

**Property 7: Context-aware comment generation**
*For any* two visits with different contexts (website, time, behavior patterns), the AI Commentary Engine should generate different comments that reflect the contextual differences
**Validates: Requirements 2.2**

**Property 8: Appropriate tone maintenance**
*For any* generated comment, the content should pass moderation checks for sarcastic but non-offensive tone
**Validates: Requirements 2.3**

**Property 9: Comment deduplication**
*For any* website visited multiple times within 24 hours, the AI Commentary Engine should generate unique comments for each visit
**Validates: Requirements 2.4**

**Property 10: Site-specific comment relevance**
*For any* generated comment, the text should contain references specific to the visited website's content or purpose
**Validates: Requirements 2.5**

### Mobile App Blocking Properties

**Property 11: App blocking enforcement**
*For any* user-configured distracting app, the Mobile Component should prevent access during active focus sessions
**Validates: Requirements 3.1**

**Property 12: Blocked app feedback**
*For any* attempt to open a blocked app during a focus session, the Mobile Component should display a focus reminder message
**Validates: Requirements 3.2**

**Property 13: App configuration persistence**
*For any* changes to the blocked apps list, the configuration should persist across app restarts and device reboots
**Validates: Requirements 3.3**

**Property 14: Emergency override functionality**
*For any* emergency override activation, blocked apps should become accessible for the specified duration and then automatically return to blocked state
**Validates: Requirements 3.4**

**Property 15: Focus mode state restoration**
*For any* focus mode deactivation, all previously blocked apps should become immediately accessible
**Validates: Requirements 3.5**

### Focus Buddy UI Properties

**Property 16: Real-time streak display**
*For any* focus session, the Focus Buddy should update the displayed streak duration in real-time without manual refresh
**Validates: Requirements 4.1**

**Property 17: UI persistence across contexts**
*For any* tab switch or screen change, the Focus Buddy should remain visible and maintain its state
**Validates: Requirements 4.2**

**Property 18: Streak break handling**
*For any* focus streak break, the Focus Buddy should reset the counter to zero and display encouraging feedback
**Validates: Requirements 4.3**

**Property 19: Milestone celebration system**
*For any* focus streak reaching 1, 2, 4, or 8 hours, the Focus Buddy should trigger appropriate celebration animations and messages
**Validates: Requirements 4.4**

**Property 20: Historical data retention**
*For any* focus streak data older than 30 days, the system should automatically archive or remove it while maintaining the most recent 30 days of history
**Validates: Requirements 4.5**

### Waste Meter Properties

**Property 21: Automatic waste tracking initiation**
*For any* visit to YouTube Shorts or similar short-form content, the Waste Meter should begin tracking time immediately upon URL detection
**Validates: Requirements 5.1**

**Property 22: Real-time waste time updates**
*For any* active waste tracking session, the Waste Meter should update the displayed time in real-time
**Validates: Requirements 5.2**

**Property 23: Accurate summary generation**
*For any* time period, the Waste Meter should generate daily and weekly summaries that accurately reflect the total time spent on short-form content
**Validates: Requirements 5.3**

**Property 24: Threshold-based warning system**
*For any* user-defined threshold, the Waste Meter should display warning messages when the accumulated time exceeds the threshold
**Validates: Requirements 5.4**

**Property 25: AI integration for usage feedback**
*For any* significant waste time accumulation, the Waste Meter should trigger the AI Commentary Engine to generate contextual feedback about usage patterns
**Validates: Requirements 5.5**

### Cross-Platform Synchronization Properties

**Property 26: Focus data sync performance**
*For any* focus streak update on one platform, the change should propagate to all other platforms within 30 seconds
**Validates: Requirements 6.1**

**Property 27: Preference consistency**
*For any* user preference change on one platform, the same preference should be reflected on all other platforms after synchronization
**Validates: Requirements 6.2**

**Property 28: Status propagation**
*For any* focus status change on one platform, all other connected platforms should reflect the updated status
**Validates: Requirements 6.3**

**Property 29: Offline change queuing**
*For any* changes made while offline, the system should queue them for synchronization when connectivity is restored
**Validates: Requirements 6.4**

**Property 30: Data encryption**
*For any* data synchronized between platforms, the transmission should use end-to-end encryption to protect user privacy
**Validates: Requirements 6.5**

### Documentation Properties

**Property 31: API documentation completeness**
*For any* public interface in the system, there should be corresponding API documentation in Markdown format
**Validates: Requirements 7.1**

**Property 32: Installation instruction availability**
*For any* system component (browser extension or mobile app), there should be complete setup and installation instructions
**Validates: Requirements 7.2**

**Property 33: Configuration documentation**
*For any* user-configurable option or customization feature, there should be corresponding documentation explaining its purpose and usage
**Validates: Requirements 7.3**

**Property 34: Troubleshooting guide coverage**
*For any* common system issue or error condition, there should be a corresponding troubleshooting guide with resolution steps
**Validates: Requirements 7.4**

**Property 35: Architecture documentation accuracy**
*For any* system component or interaction, the architecture diagrams and documentation should accurately reflect the current implementation
**Validates: Requirements 7.5**

## Error Handling

### Browser Extension Error Handling

**Tab Monitoring Errors:**
- Handle browser API failures gracefully with retry mechanisms
- Implement fallback monitoring using content scripts when background script fails
- Log errors locally for debugging while maintaining user privacy
- Provide user notifications for critical monitoring failures

**Site Classification Errors:**
- Default to "unknown" category for unclassifiable sites
- Implement offline classification using cached patterns
- Allow user override for misclassified sites
- Gracefully handle network failures during ML-based classification

**Storage Errors:**
- Implement data corruption detection and recovery
- Provide data export/import functionality for backup
- Handle storage quota exceeded scenarios
- Maintain data integrity during concurrent access

### Mobile App Error Handling

**App Blocking Errors:**
- Handle platform API failures with graceful degradation
- Provide alternative blocking methods when primary APIs fail
- Implement user notifications for blocking failures
- Maintain emergency override functionality even during errors

**Synchronization Errors:**
- Implement exponential backoff for failed sync attempts
- Handle network connectivity issues with offline queuing
- Resolve sync conflicts using configurable resolution strategies
- Provide manual conflict resolution UI for complex cases

**Permission Errors:**
- Guide users through permission granting process
- Provide clear explanations for required permissions
- Implement graceful degradation when permissions are denied
- Offer alternative functionality when possible

### AI Commentary Engine Error Handling

**API Failures:**
- Implement fallback to cached comments when API is unavailable
- Use pre-approved comment database for offline scenarios
- Handle rate limiting with intelligent request queuing
- Provide user feedback for extended service outages

**Content Moderation Failures:**
- Default to safe, pre-approved comments when moderation fails
- Implement multiple moderation layers for redundancy
- Allow user reporting of inappropriate content
- Maintain audit logs for moderation decisions

**Performance Issues:**
- Implement request timeouts and circuit breakers
- Cache frequently requested comments
- Use background processing for non-critical comment generation
- Provide user controls for comment frequency

### Data Integrity and Recovery

**Corruption Detection:**
- Implement checksums for critical data structures
- Perform periodic data integrity checks
- Detect and repair minor data corruption automatically
- Provide data recovery tools for major corruption

**Backup and Recovery:**
- Automatic local backups of user data
- Cloud backup for premium users (with encryption)
- Data export functionality in standard formats
- Import functionality for data migration

**Version Compatibility:**
- Handle data format migrations between versions
- Maintain backward compatibility for at least 2 major versions
- Provide clear upgrade paths and migration tools
- Test data migration thoroughly before releases

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches to ensure comprehensive coverage:

**Unit Tests:**
- Focus on specific examples, edge cases, and error conditions
- Test integration points between components
- Verify concrete behavior with known inputs and expected outputs
- Cover error handling and boundary conditions

**Property-Based Tests:**
- Verify universal properties that hold for all inputs
- Use randomized input generation to discover edge cases
- Test system behavior across wide input ranges
- Validate correctness properties from the design document

### Property-Based Testing Configuration

**Framework Selection:**
- **JavaScript/TypeScript**: fast-check library for browser extension
- **Swift**: SwiftCheck library for iOS mobile app
- **Kotlin**: kotlinx.test with property-based testing extensions for Android
- **Integration Tests**: Playwright with property-based test data generation

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Configurable iteration count based on test complexity
- Seed-based randomization for reproducible test failures
- Timeout configuration for long-running property tests

**Property Test Implementation:**
Each correctness property from the design document must be implemented as a property-based test with the following requirements:

- Each property test must reference its design document property
- Tag format: **Feature: snarky-sentinel, Property {number}: {property_text}**
- Each correctness property must be implemented by a SINGLE property-based test
- Property tests must generate diverse, realistic test data
- Property tests must include shrinking for minimal failing examples

**Example Property Test Structure:**
```typescript
// Feature: snarky-sentinel, Property 1: Real-time tab monitoring completeness
test('tab monitoring captures all events', async () => {
  await fc.assert(fc.asyncProperty(
    fc.array(fc.record({
      action: fc.constantFrom('activate', 'update', 'create', 'remove'),
      tabId: fc.integer(1, 1000),
      url: fc.webUrl()
    })),
    async (tabEvents) => {
      const monitor = new TabMonitor();
      const capturedEvents = [];
      
      monitor.onEvent((event) => capturedEvents.push(event));
      
      for (const event of tabEvents) {
        await simulateTabEvent(event);
      }
      
      // Property: All events should be captured
      expect(capturedEvents).toHaveLength(tabEvents.length);
      expect(capturedEvents).toEqual(expect.arrayContaining(tabEvents));
    }
  ));
});
```

### Unit Testing Strategy

**Component-Level Testing:**
- Test individual modules in isolation with mocked dependencies
- Focus on public API contracts and error conditions
- Use dependency injection for testability
- Maintain high code coverage (>90%) for critical components

**Integration Testing:**
- Test component interactions and data flow
- Verify cross-platform synchronization behavior
- Test error propagation and recovery mechanisms
- Use test doubles for external services (OpenAI API, browser APIs)

**End-to-End Testing:**
- Automated browser testing using Playwright
- Mobile app testing using platform-specific frameworks (XCTest, Espresso)
- Cross-platform synchronization testing
- Performance testing for real-time requirements

### Test Data Management

**Realistic Test Data:**
- Generate realistic browsing patterns for testing
- Create diverse user profiles and preferences
- Use anonymized real-world data patterns where possible
- Implement data generators for consistent test scenarios

**Privacy-Preserving Testing:**
- Never use real user data in tests
- Generate synthetic data that matches real patterns
- Implement data anonymization for any production data used in testing
- Ensure test data cleanup and isolation

### Performance Testing

**Real-Time Requirements:**
- Test 2-second detection requirement for non-work sites
- Test 3-second comment generation requirement
- Test 30-second synchronization requirement
- Use performance budgets and automated performance regression detection

**Load Testing:**
- Test system behavior under high tab switching frequency
- Test AI commentary engine under high request volume
- Test synchronization performance with large datasets
- Test mobile app blocking under rapid app switching

**Memory and Resource Testing:**
- Monitor memory usage during extended sessions
- Test for memory leaks in long-running components
- Monitor CPU usage and battery impact on mobile
- Test storage usage growth and cleanup

### Continuous Testing

**Automated Test Execution:**
- Run unit tests on every commit
- Run property-based tests on pull requests
- Run integration tests on staging deployments
- Run performance tests on release candidates

**Test Environment Management:**
- Maintain separate test environments for different test types
- Use containerization for consistent test environments
- Implement test data seeding and cleanup automation
- Monitor test environment health and availability

**Quality Gates:**
- Require all tests to pass before merging
- Maintain code coverage thresholds
- Require performance benchmarks to pass
- Implement security scanning and vulnerability testing
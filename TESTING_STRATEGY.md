# 🧪 Testing Strategy Document
## Comprehensive Testing Architecture & Quality Assurance

---

## 🎯 Testing Philosophy & Principles

### **Testing Pyramid Strategy**
```typescript
const testingPyramid = {
  // Unit Tests (70% of all tests)
  unitTests: {
    purpose: "Test individual functions and components in isolation",
    tools: ["Vitest", "Jest", "@testing-library/react"],
    coverage: "> 90% for critical business logic",
    speed: "< 1ms per test",
    scope: [
      "Pure functions and utilities",
      "React component logic",
      "API service functions",
      "Business logic algorithms",
      "AI service integrations"
    ]
  },
  
  // Integration Tests (20% of all tests)  
  integrationTests: {
    purpose: "Test component interactions and API integrations",
    tools: ["Vitest", "@testing-library/react", "MSW"],
    coverage: "> 80% of user workflows",
    speed: "< 100ms per test",
    scope: [
      "Component integration with APIs",
      "Database operations", 
      "Third-party service integrations",
      "User authentication flows",
      "AI service chains"
    ]
  },
  
  // End-to-End Tests (10% of all tests)
  e2eTests: {
    purpose: "Test complete user journeys and critical paths",
    tools: ["Playwright", "Cypress"],
    coverage: "> 95% of critical user flows",
    speed: "< 30s per test scenario",
    scope: [
      "Complete user registration and login",
      "Contact form submission with AI processing",
      "Content personalization workflows",
      "Cross-browser compatibility",
      "Mobile responsiveness"
    ]
  }
};
```

---

## 🔧 Unit Testing Architecture

### **Component Testing Strategy**
```typescript
// Example: Button Component Tests
describe('Button Component', () => {
  // Visual Variants Testing
  describe('Visual Variants', () => {
    test.each([
      ['primary', 'corporate'],
      ['secondary', 'academic'], 
      ['outline', 'entrepreneurial'],
      ['ghost', 'civic']
    ])('renders %s variant with %s context correctly', (variant, context) => {
      render(
        <Button variant={variant} context={context}>
          Test Button
        </Button>
      );
      
      expect(screen.getByRole('button')).toHaveClass(
        getExpectedClasses(variant, context)
      );
    });
  });
  
  // Accessibility Testing
  describe('Accessibility', () => {
    test('has proper ARIA attributes', () => {
      render(
        <Button disabled loading>
          Loading Button
        </Button>
      );
      
      const button = screen.getByRole('button');
      expect(button).toHaveAttribute('aria-disabled', 'true');
      expect(button).toHaveAttribute('aria-busy', 'true');
    });
    
    test('supports keyboard navigation', async () => {
      const handleClick = vi.fn();
      render(<Button onClick={handleClick}>Clickable</Button>);
      
      const button = screen.getByRole('button');
      await user.type(button, '{enter}');
      expect(handleClick).toHaveBeenCalled();
    });
  });
  
  // Animation Testing
  describe('Animations', () => {
    test('applies hover animations correctly', async () => {
      render(<Button>Hover Me</Button>);
      
      const button = screen.getByRole('button');
      await user.hover(button);
      
      expect(button).toHaveClass('hover:scale-105');
    });
  });
});
```

### **AI Service Testing**
```typescript
// AI Service Mock Testing
describe('AI Content Generation Service', () => {
  // Mock OpenAI API
  beforeEach(() => {
    vi.mocked(openai.chat.completions.create).mockImplementation(
      async (params) => ({
        id: 'test-completion',
        choices: [{
          message: {
            content: 'Generated test content based on: ' + params.messages[0].content,
            role: 'assistant'
          }
        }],
        usage: { prompt_tokens: 10, completion_tokens: 20, total_tokens: 30 }
      })
    );
  });
  
  test('generates content with proper context', async () => {
    const result = await generateContent({
      prompt: 'Create a professional bio',
      context: { 
        visitorProfile: { persona: 'corporate' },
        section: 'about',
        tone: 'professional'
      }
    });
    
    expect(result.content).toContain('Generated test content');
    expect(result.metadata.tokens).toBe(30);
  });
  
  test('handles API rate limiting gracefully', async () => {
    vi.mocked(openai.chat.completions.create).mockRejectedValueOnce(
      new Error('Rate limit exceeded')
    );
    
    const result = await generateContent({ prompt: 'Test' });
    
    expect(result.error).toBe('Rate limit exceeded');
    expect(result.fallback).toBeDefined();
  });
  
  test('caches responses appropriately', async () => {
    const prompt = 'Test caching';
    
    // First call
    await generateContent({ prompt });
    // Second call should use cache
    await generateContent({ prompt });
    
    expect(openai.chat.completions.create).toHaveBeenCalledTimes(1);
  });
});
```

---

## 🔗 Integration Testing Framework

### **API Integration Tests**
```typescript
// API Route Testing
describe('/api/ai/content/generate', () => {
  test('generates content with proper authentication', async () => {
    const response = await request(app)
      .post('/api/ai/content/generate')
      .set('Authorization', `Bearer ${testToken}`)
      .send({
        prompt: 'Generate professional summary',
        context: { visitorProfile: { persona: 'corporate' } }
      });
    
    expect(response.status).toBe(200);
    expect(response.body).toMatchObject({
      content: expect.any(String),
      confidence: expect.any(Number),
      metadata: expect.objectContaining({
        model: expect.any(String),
        processingTime: expect.any(Number)
      })
    });
  });
  
  test('handles rate limiting correctly', async () => {
    // Make multiple rapid requests
    const requests = Array(10).fill().map(() =>
      request(app)
        .post('/api/ai/content/generate')
        .set('Authorization', `Bearer ${testToken}`)
        .send({ prompt: 'Test' })
    );
    
    const responses = await Promise.all(requests);
    const rateLimitedResponses = responses.filter(r => r.status === 429);
    
    expect(rateLimitedResponses.length).toBeGreaterThan(0);
  });
});

// Database Integration Tests
describe('Database Operations', () => {
  test('visitor tracking works correctly', async () => {
    const visitorData = {
      fingerprint: 'test-fingerprint',
      ipAddress: '127.0.0.1',
      userAgent: 'Test Browser'
    };
    
    const visitor = await createVisitor(visitorData);
    
    expect(visitor.id).toBeDefined();
    expect(visitor.fingerprint).toBe(visitorData.fingerprint);
    
    // Verify in database
    const storedVisitor = await getVisitorByFingerprint('test-fingerprint');
    expect(storedVisitor).toMatchObject(visitorData);
  });
  
  test('analytics events are recorded properly', async () => {
    const event = {
      eventType: 'page_view',
      visitorId: 'test-visitor',
      data: { page: '/about', section: 'experience' }
    };
    
    await recordAnalyticsEvent(event);
    
    const events = await getEventsByVisitor('test-visitor');
    expect(events).toHaveLength(1);
    expect(events[0]).toMatchObject(event);
  });
});
```

### **Third-Party Service Integration**
```typescript
// LinkedIn API Integration Tests
describe('LinkedIn Integration', () => {
  test('fetches profile data correctly', async () => {
    // Mock LinkedIn API response
    nock('https://api.linkedin.com')
      .get('/v2/people/(id:test-user)')
      .reply(200, mockLinkedInProfile);
    
    const profile = await fetchLinkedInProfile('test-user');
    
    expect(profile).toMatchObject({
      name: expect.any(String),
      headline: expect.any(String),
      connections: expect.any(Number)
    });
  });
  
  test('handles API failures gracefully', async () => {
    nock('https://api.linkedin.com')
      .get('/v2/people/(id:test-user)')
      .reply(500, { error: 'Internal Server Error' });
    
    const result = await fetchLinkedInProfile('test-user');
    
    expect(result.error).toBeDefined();
    expect(result.cached).toBe(true); // Should fall back to cached data
  });
});

// Home Assistant Integration Tests  
describe('Home Assistant Integration', () => {
  test('fetches entity states correctly', async () => {
    nock('https://home.ashishtandon.me')
      .get('/api/states')
      .reply(200, mockHAStates);
    
    const states = await fetchHomeAssistantStates();
    
    expect(states).toBeInstanceOf(Array);
    expect(states[0]).toMatchObject({
      entity_id: expect.any(String),
      state: expect.any(String),
      last_changed: expect.any(String)
    });
  });
});
```

---

## 🎭 End-to-End Testing Suite

### **Critical User Journeys**
```typescript
// Playwright E2E Tests
describe('Critical User Journeys', () => {
  test('Corporate visitor discovers speaking opportunities', async ({ page }) => {
    // 1. Visit homepage
    await page.goto('/');
    await expect(page.locator('h1')).toContainText('Ashish Tandon');
    
    // 2. Use command palette to search for speaking
    await page.keyboard.press('Meta+k');
    await page.fill('[placeholder*="Search"]', 'speaking');
    await page.click('text=Speaking Portfolio');
    
    // 3. Explore speaking topics
    await expect(page.locator('[data-testid="speaking-gallery"]')).toBeVisible();
    await page.click('text=Agile Transformation');
    
    // 4. Watch video preview
    await page.click('[data-testid="video-play-button"]');
    await expect(page.locator('video')).toBeVisible();
    
    // 5. Submit speaking inquiry
    await page.click('text=Book Speaking Engagement');
    await page.fill('[name="name"]', 'Jane Corporate');
    await page.fill('[name="email"]', 'jane@corporation.com');
    await page.selectOption('[name="inquiryType"]', 'keynote');
    await page.fill('[name="message"]', 'Interested in agile transformation keynote');
    
    await page.click('button[type="submit"]');
    
    // 6. Verify AI processing and confirmation
    await expect(page.locator('text=Thank you')).toBeVisible();
    await expect(page.locator('text=AI has categorized')).toBeVisible();
  });
  
  test('Student explores teaching experience and blog', async ({ page }) => {
    await page.goto('/');
    
    // 1. Navigate to about section
    await page.click('nav a[href="#about"]');
    await expect(page.locator('[data-section="about"]')).toBeInViewport();
    
    // 2. Explore global teaching experience
    await page.click('[data-testid="travel-map"]');
    await page.click('[data-country="germany"]');
    
    // 3. Read teaching story modal
    await expect(page.locator('[role="dialog"]')).toBeVisible();
    await expect(page.locator('text=Aachen')).toBeVisible();
    
    await page.press('Escape');
    
    // 4. Browse blog for teaching content
    await page.click('nav a[href="/blog"]');
    await page.click('button:text("Teaching")');
    
    // 5. Read a blog post
    await page.click('article:first-child a');
    await expect(page.locator('article h1')).toBeVisible();
    
    // 6. Use AI-powered content recommendations
    await expect(page.locator('[data-testid="related-posts"]')).toBeVisible();
  });
  
  test('Mobile user experience is fully functional', async ({ page }) => {
    // Set mobile viewport
    await page.setViewportSize({ width: 375, height: 667 });
    await page.goto('/');
    
    // 1. Mobile navigation works
    await page.click('[data-testid="mobile-menu-button"]');
    await expect(page.locator('[data-testid="mobile-menu"]')).toBeVisible();
    
    // 2. Touch gestures work for timeline
    const timeline = page.locator('[data-testid="experience-timeline"]');
    await timeline.scrollIntoViewIfNeeded();
    
    // Swipe gesture simulation
    await timeline.hover();
    await page.mouse.down();
    await page.mouse.move(100, 0);
    await page.mouse.up();
    
    // 3. Command palette works on mobile
    await page.click('[data-testid="search-button"]');
    await expect(page.locator('[data-testid="command-palette"]')).toBeVisible();
    
    // 4. Forms are touch-friendly
    await page.click('nav a[href="#contact"]');
    const nameInput = page.locator('[name="name"]');
    
    // Check touch target size
    const box = await nameInput.boundingBox();
    expect(box?.height).toBeGreaterThanOrEqual(44); // Minimum touch target
  });
});
```

### **Cross-Browser Compatibility Tests**
```typescript
// Cross-browser testing configuration
const browsers = ['chromium', 'firefox', 'webkit'];

browsers.forEach(browserName => {
  test.describe(`${browserName} compatibility`, () => {
    test('AI features work correctly', async ({ browser }) => {
      const context = await browser.newContext();
      const page = await context.newPage();
      
      await page.goto('/');
      
      // Test voice synthesis
      if (browserName !== 'webkit') { // WebKit has limited Web Speech API
        await page.click('[data-testid="voice-narration"]');
        await expect(page.locator('[aria-live="polite"]')).toContainText('Playing');
      }
      
      // Test 3D graphics
      await expect(page.locator('canvas')).toBeVisible();
      
      // Test WebGL support
      const webglSupported = await page.evaluate(() => {
        const canvas = document.createElement('canvas');
        return !!(canvas.getContext('webgl') || canvas.getContext('experimental-webgl'));
      });
      
      if (webglSupported) {
        await expect(page.locator('[data-testid="particle-system"]')).toBeVisible();
      }
      
      await context.close();
    });
    
    test('responsive design works correctly', async ({ browser }) => {
      const context = await browser.newContext();
      const page = await context.newPage();
      
      // Test multiple viewport sizes
      const viewports = [
        { width: 375, height: 667 },   // Mobile
        { width: 768, height: 1024 },  // Tablet
        { width: 1920, height: 1080 }  // Desktop
      ];
      
      for (const viewport of viewports) {
        await page.setViewportSize(viewport);
        await page.goto('/');
        
        // Check navigation adapts
        if (viewport.width < 768) {
          await expect(page.locator('[data-testid="mobile-menu-button"]')).toBeVisible();
        } else {
          await expect(page.locator('[data-testid="desktop-nav"]')).toBeVisible();
        }
        
        // Check content is readable
        await expect(page.locator('h1')).toBeVisible();
      }
      
      await context.close();
    });
  });
});
```

---

## 🔍 Performance Testing

### **Load Testing Strategy**
```typescript
// Artillery.io configuration for load testing
const loadTestingConfig = {
  config: {
    target: 'https://ashishtandon.me',
    phases: [
      { duration: 60, arrivalRate: 10, name: 'Warm up' },
      { duration: 120, arrivalRate: 50, name: 'Ramp up' },
      { duration: 300, arrivalRate: 100, name: 'Sustained load' },
      { duration: 60, arrivalRate: 200, name: 'Spike test' }
    ],
    processor: './load-test-processor.js'
  },
  
  scenarios: [
    {
      name: 'Homepage visitor journey',
      weight: 40,
      flow: [
        { get: { url: '/' } },
        { think: 3 },
        { get: { url: '/api/ai/personalize', headers: { 'x-visitor-id': '{{ $uuid }}' } } },
        { think: 5 },
        { get: { url: '/#about' } },
        { think: 10 }
      ]
    },
    
    {
      name: 'Blog reader journey', 
      weight: 30,
      flow: [
        { get: { url: '/blog' } },
        { think: 2 },
        { get: { url: '/blog/{{ $randomString() }}' } },
        { think: 30 },
        { post: { 
          url: '/api/analytics/track',
          json: { eventType: 'page_view', section: 'blog' }
        }}
      ]
    },
    
    {
      name: 'AI feature interaction',
      weight: 20,
      flow: [
        { get: { url: '/' } },
        { post: {
          url: '/api/ai/content/generate',
          json: { prompt: 'Generate bio', context: { persona: 'corporate' } }
        }},
        { post: {
          url: '/api/ai/translate', 
          json: { text: 'Hello world', targetLanguage: 'es' }
        }}
      ]
    }
  ],
  
  // Performance thresholds
  thresholds: {
    'http.response_time.p95': 2000,    // 95% of requests under 2s
    'http.response_time.p99': 5000,    // 99% of requests under 5s
    'http.request_rate': "> 100",      // Maintain >100 req/s
    'vusers.failed': "< 1%"            // <1% failure rate
  }
};
```

### **Lighthouse Performance Testing**
```typescript
// Automated Lighthouse testing
describe('Performance Metrics', () => {
  test('homepage meets Core Web Vitals', async () => {
    const { lhr } = await lighthouse('https://ashishtandon.me', {
      port: 9222,
      onlyCategories: ['performance'],
      settings: {
        formFactor: 'desktop',
        throttling: {
          rttMs: 40,
          throughputKbps: 10240,
          cpuSlowdownMultiplier: 1
        }
      }
    });
    
    // Core Web Vitals thresholds
    expect(lhr.audits['largest-contentful-paint'].numericValue).toBeLessThan(2500);
    expect(lhr.audits['first-input-delay'].numericValue).toBeLessThan(100);  
    expect(lhr.audits['cumulative-layout-shift'].numericValue).toBeLessThan(0.1);
    
    // Additional performance metrics
    expect(lhr.audits['speed-index'].numericValue).toBeLessThan(3000);
    expect(lhr.audits['total-blocking-time'].numericValue).toBeLessThan(200);
  });
  
  test('mobile performance is acceptable', async () => {
    const { lhr } = await lighthouse('https://ashishtandon.me', {
      port: 9222,
      onlyCategories: ['performance'],
      settings: {
        formFactor: 'mobile',
        throttling: {
          rttMs: 150,
          throughputKbps: 1638.4,
          cpuSlowdownMultiplier: 4
        }
      }
    });
    
    expect(lhr.categories.performance.score).toBeGreaterThanOrEqual(0.8);
  });
});
```

---

## ♿ Accessibility Testing

### **Automated Accessibility Testing**
```typescript
// Axe-core integration for accessibility testing
describe('Accessibility Compliance', () => {
  test('homepage meets WCAG 2.1 AA standards', async () => {
    render(<HomePage />);
    
    const results = await axe(document.body);
    expect(results).toHaveNoViolations();
  });
  
  test('color contrast meets requirements', async ({ page }) => {
    await page.goto('/');
    
    // Test all text elements for contrast
    const contrastResults = await page.evaluate(async () => {
      const { default: axe } = await import('axe-core');
      return axe.run(document, {
        rules: {
          'color-contrast': { enabled: true },
          'color-contrast-enhanced': { enabled: true }
        }
      });
    });
    
    expect(contrastResults.violations).toHaveLength(0);
  });
  
  test('keyboard navigation works throughout site', async ({ page }) => {
    await page.goto('/');
    
    // Tab through all focusable elements
    let focusedElement = await page.locator(':focus').textContent();
    const tabSequence = [focusedElement];
    
    for (let i = 0; i < 20; i++) {
      await page.keyboard.press('Tab');
      focusedElement = await page.locator(':focus').textContent();
      tabSequence.push(focusedElement);
    }
    
    // Verify logical tab order
    expect(tabSequence).toContain('Skip to main content');
    expect(tabSequence).toContain('Home');
    expect(tabSequence).toContain('About');
  });
  
  test('screen reader announcements work correctly', async ({ page }) => {
    await page.goto('/');
    
    // Test live region announcements
    await page.click('[data-testid="ai-generate-content"]');
    
    const announcement = await page.locator('[aria-live="polite"]').textContent();
    expect(announcement).toContain('Generating content');
  });
});
```

### **Manual Accessibility Testing Checklist**
```typescript
const a11yTestingChecklist = {
  // Screen Reader Testing
  screenReader: [
    "Test with NVDA (Windows)",
    "Test with JAWS (Windows)",
    "Test with VoiceOver (macOS)",
    "Test with Orca (Linux)",
    "Verify heading structure is logical",
    "Check image alt text descriptions",
    "Validate form label associations",
    "Test dynamic content announcements"
  ],
  
  // Keyboard Navigation
  keyboard: [
    "All functionality accessible via keyboard",
    "Tab order is logical and visible",
    "Focus indicators are clearly visible",
    "Escape key closes modals/dropdowns",
    "Arrow keys work in custom components",
    "Enter and Space activate buttons",
    "Skip links allow content navigation"
  ],
  
  // Visual Testing
  visual: [
    "Test at 400% zoom level",
    "Verify with Windows High Contrast mode",
    "Check with various color blind simulators",
    "Test in bright sunlight conditions",
    "Verify with reduced motion preferences",
    "Check focus indicators visibility",
    "Test with inverted colors"
  ],
  
  // Cognitive Accessibility
  cognitive: [
    "Clear and simple language used",
    "Complex interactions have help text",
    "Error messages are descriptive",
    "Time limits have extensions available",
    "Auto-playing content can be paused",
    "Flashing content stays under thresholds"
  ]
};
```

---

## 🚀 CI/CD Testing Integration

### **Pre-commit Testing Hooks**
```bash
#!/bin/bash
# .husky/pre-commit

# Run type checking
echo "🔍 Running TypeScript checks..."
npm run type-check || exit 1

# Run linting
echo "🧹 Running ESLint..."
npm run lint || exit 1

# Run unit tests for changed files
echo "🧪 Running tests for changed files..."
npm run test:changed || exit 1

# Run accessibility tests
echo "♿ Running accessibility checks..."
npm run test:a11y || exit 1

echo "✅ Pre-commit checks passed!"
```

### **Test Reporting & Analytics**
```typescript
const testReporting = {
  // Coverage Reporting
  coverage: {
    tool: "c8",
    thresholds: {
      global: {
        branches: 80,
        functions: 85,
        lines: 90,
        statements: 90
      },
      perFile: {
        branches: 70,
        functions: 75,
        lines: 80,
        statements: 80
      }
    },
    exclude: [
      "**/*.test.ts",
      "**/*.spec.ts", 
      "**/node_modules/**",
      "**/.next/**"
    ]
  },
  
  // Test Results Dashboard
  dashboard: {
    tool: "Allure Reports",
    features: [
      "Test execution trends",
      "Flaky test detection",
      "Performance regression tracking",
      "Browser compatibility matrix",
      "Accessibility compliance status"
    ]
  },
  
  // Notifications
  notifications: {
    slack: {
      channel: "#dev-testing",
      triggers: ["test failures", "coverage drops", "performance regression"]
    },
    email: {
      recipients: ["dev-team@ashishtandon.me"],
      triggers: ["critical test failures", "deployment test results"]
    }
  }
};
```

This comprehensive testing strategy ensures robust quality assurance across all aspects of the AI-powered portfolio website.
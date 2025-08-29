# 🎨 Component Design System
## Complete UI Component Architecture & Design Tokens

---

## 🎯 Design System Philosophy

### **Core Design Principles**
```typescript
const designPrinciples = {
  accessibility: "WCAG 2.1 AA compliance by default",
  consistency: "Unified visual language across all components",
  scalability: "Components that adapt to different contexts",
  performance: "Optimized for speed and low bundle size",
  maintainability: "Self-contained, well-documented components",
  personality: "Professional yet approachable, with humor integration"
};
```

---

## 🎨 Design Tokens Foundation

### **Color System (Radix Colors)**
```typescript
// Base Color Palette
const colorTokens = {
  // Brand Colors
  brand: {
    corporate: {
      1: "hsl(210, 100%, 98%)",      // lightest
      9: "hsl(210, 100%, 50%)",      // primary
      12: "hsl(210, 100%, 12%)"      // darkest
    },
    academic: {
      1: "hsl(136, 100%, 98%)",
      9: "hsl(136, 50%, 35%)",
      12: "hsl(136, 100%, 8%)"
    },
    entrepreneurial: {
      1: "hsl(24, 100%, 98%)",
      9: "hsl(24, 100%, 60%)",
      12: "hsl(24, 100%, 15%)"
    },
    civic: {
      1: "hsl(270, 100%, 98%)",
      9: "hsl(270, 60%, 50%)",
      12: "hsl(270, 100%, 12%)"
    }
  },
  
  // Neutral Palette
  neutral: {
    1: "hsl(0, 0%, 99%)",         // background
    2: "hsl(0, 0%, 97.3%)",       // surface
    3: "hsl(0, 0%, 95.1%)",       // component background
    4: "hsl(0, 0%, 93%)",         // hover background
    5: "hsl(0, 0%, 90.9%)",       // active background
    6: "hsl(0, 0%, 88.7%)",       // subtle border
    7: "hsl(0, 0%, 85.8%)",       // UI element border
    8: "hsl(0, 0%, 78%)",         // hovered border
    9: "hsl(0, 0%, 56.1%)",       // solid background
    10: "hsl(0, 0%, 52.3%)",      // hovered solid
    11: "hsl(0, 0%, 43.5%)",      // low contrast text
    12: "hsl(0, 0%, 9%)"          // high contrast text
  },
  
  // Semantic Colors
  semantic: {
    success: { base: "hsl(142, 76%, 36%)", bg: "hsl(143, 85%, 96%)" },
    warning: { base: "hsl(38, 92%, 50%)", bg: "hsl(49, 100%, 96%)" },
    error: { base: "hsl(358, 75%, 59%)", bg: "hsl(359, 100%, 97%)" },
    info: { base: "hsl(208, 100%, 47%)", bg: "hsl(208, 100%, 97%)" }
  }
};
```

### **Typography System**
```typescript
const typographyTokens = {
  fontFamily: {
    sans: ["Inter Variable", "system-ui", "sans-serif"],
    mono: ["JetBrains Mono Variable", "Monaco", "monospace"],
    display: ["Inter Variable", "system-ui", "sans-serif"]
  },
  
  fontSize: {
    xs: ["0.75rem", { lineHeight: "1rem" }],      // 12px
    sm: ["0.875rem", { lineHeight: "1.25rem" }],   // 14px
    base: ["1rem", { lineHeight: "1.5rem" }],      // 16px
    lg: ["1.125rem", { lineHeight: "1.75rem" }],   // 18px
    xl: ["1.25rem", { lineHeight: "1.75rem" }],    // 20px
    "2xl": ["1.5rem", { lineHeight: "2rem" }],     // 24px
    "3xl": ["1.875rem", { lineHeight: "2.25rem" }], // 30px
    "4xl": ["2.25rem", { lineHeight: "2.5rem" }],  // 36px
    "5xl": ["3rem", { lineHeight: "1" }],          // 48px
    "6xl": ["3.75rem", { lineHeight: "1" }],       // 60px
    "7xl": ["4.5rem", { lineHeight: "1" }],        // 72px
    "8xl": ["6rem", { lineHeight: "1" }],          // 96px
    "9xl": ["8rem", { lineHeight: "1" }]           // 128px
  },
  
  fontWeight: {
    thin: "100",
    extralight: "200",
    light: "300",
    normal: "400",
    medium: "500",
    semibold: "600",
    bold: "700",
    extrabold: "800",
    black: "900"
  },
  
  letterSpacing: {
    tighter: "-0.05em",
    tight: "-0.025em",
    normal: "0em",
    wide: "0.025em",
    wider: "0.05em",
    widest: "0.1em"
  }
};
```

### **Spacing & Layout System**
```typescript
const spacingTokens = {
  spacing: {
    px: "1px",
    0: "0",
    0.5: "0.125rem",  // 2px
    1: "0.25rem",     // 4px
    1.5: "0.375rem",  // 6px
    2: "0.5rem",      // 8px
    2.5: "0.625rem",  // 10px
    3: "0.75rem",     // 12px
    3.5: "0.875rem",  // 14px
    4: "1rem",        // 16px
    5: "1.25rem",     // 20px
    6: "1.5rem",      // 24px
    7: "1.75rem",     // 28px
    8: "2rem",        // 32px
    9: "2.25rem",     // 36px
    10: "2.5rem",     // 40px
    11: "2.75rem",    // 44px
    12: "3rem",       // 48px
    14: "3.5rem",     // 56px
    16: "4rem",       // 64px
    20: "5rem",       // 80px
    24: "6rem",       // 96px
    28: "7rem",       // 112px
    32: "8rem",       // 128px
    36: "9rem",       // 144px
    40: "10rem",      // 160px
    44: "11rem",      // 176px
    48: "12rem",      // 192px
    52: "13rem",      // 208px
    56: "14rem",      // 224px
    60: "15rem",      // 240px
    64: "16rem",      // 256px
    72: "18rem",      // 288px
    80: "20rem",      // 320px
    96: "24rem"       // 384px
  },
  
  borderRadius: {
    none: "0",
    sm: "0.125rem",    // 2px
    DEFAULT: "0.25rem", // 4px
    md: "0.375rem",    // 6px
    lg: "0.5rem",      // 8px
    xl: "0.75rem",     // 12px
    "2xl": "1rem",     // 16px
    "3xl": "1.5rem",   // 24px
    full: "9999px"
  },
  
  boxShadow: {
    sm: "0 1px 2px 0 rgb(0 0 0 / 0.05)",
    DEFAULT: "0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)",
    md: "0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1)",
    lg: "0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1)",
    xl: "0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1)",
    "2xl": "0 25px 50px -12px rgb(0 0 0 / 0.25)",
    inner: "inset 0 2px 4px 0 rgb(0 0 0 / 0.05)"
  }
};
```

---

## 🧩 Core Component Library

### **Button Component System**
```typescript
// Button Variants and Styles
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'outline' | 'ghost' | 'link' | 'destructive';
  size: 'xs' | 'sm' | 'md' | 'lg' | 'xl';
  loading?: boolean;
  disabled?: boolean;
  icon?: ReactNode;
  iconPosition?: 'left' | 'right';
  fullWidth?: boolean;
  context?: 'corporate' | 'academic' | 'entrepreneurial' | 'civic';
}

const buttonVariants = {
  // Primary Variants by Context
  primary: {
    corporate: "bg-blue-9 hover:bg-blue-10 text-white shadow-md hover:shadow-lg",
    academic: "bg-green-9 hover:bg-green-10 text-white shadow-md hover:shadow-lg",
    entrepreneurial: "bg-orange-9 hover:bg-orange-10 text-white shadow-md hover:shadow-lg",
    civic: "bg-purple-9 hover:bg-purple-10 text-white shadow-md hover:shadow-lg"
  },
  
  // Secondary (softer versions)
  secondary: {
    base: "bg-neutral-3 hover:bg-neutral-4 text-neutral-12 border border-neutral-7"
  },
  
  // Outline (border only)
  outline: {
    base: "border-2 bg-transparent hover:bg-neutral-2 text-neutral-11"
  },
  
  // Ghost (minimal)
  ghost: {
    base: "bg-transparent hover:bg-neutral-3 text-neutral-11"
  },
  
  // Link (text only)
  link: {
    base: "bg-transparent text-blue-11 hover:text-blue-12 hover:underline"
  },
  
  // Destructive (warning/danger)
  destructive: {
    base: "bg-red-9 hover:bg-red-10 text-white shadow-md hover:shadow-lg"
  }
};

const buttonSizes = {
  xs: "px-2 py-1 text-xs h-6",
  sm: "px-3 py-1.5 text-sm h-8",
  md: "px-4 py-2 text-base h-10",      // default
  lg: "px-6 py-2.5 text-lg h-12",
  xl: "px-8 py-3 text-xl h-14"
};
```

### **Input & Form Components**
```typescript
interface InputProps {
  variant: 'default' | 'filled' | 'flushed' | 'unstyled';
  size: 'sm' | 'md' | 'lg';
  state: 'default' | 'error' | 'success' | 'warning';
  leftIcon?: ReactNode;
  rightIcon?: ReactNode;
  helperText?: string;
  errorText?: string;
  label?: string;
  required?: boolean;
}

const inputVariants = {
  default: "border border-neutral-7 bg-white focus:border-blue-8 focus:ring-1 focus:ring-blue-8",
  filled: "bg-neutral-3 border-transparent focus:bg-white focus:border-blue-8",
  flushed: "border-b border-neutral-7 rounded-none bg-transparent focus:border-blue-8",
  unstyled: "border-none bg-transparent focus:outline-none"
};

const inputSizes = {
  sm: "px-3 py-1.5 text-sm h-8",
  md: "px-3 py-2 text-base h-10",
  lg: "px-4 py-2.5 text-lg h-12"
};

const inputStates = {
  default: "",
  error: "border-red-8 focus:border-red-8 focus:ring-red-8",
  success: "border-green-8 focus:border-green-8 focus:ring-green-8",
  warning: "border-yellow-8 focus:border-yellow-8 focus:ring-yellow-8"
};
```

### **Card Component System**
```typescript
interface CardProps {
  variant: 'elevated' | 'outlined' | 'filled' | 'ghost';
  padding: 'none' | 'sm' | 'md' | 'lg' | 'xl';
  interactive?: boolean;
  context?: 'corporate' | 'academic' | 'entrepreneurial' | 'civic';
}

const cardVariants = {
  elevated: "bg-white shadow-lg border border-neutral-6",
  outlined: "bg-white border border-neutral-7",
  filled: "bg-neutral-2 border border-neutral-6",
  ghost: "bg-transparent border-none"
};

const cardPadding = {
  none: "p-0",
  sm: "p-3",
  md: "p-4",     // default
  lg: "p-6",
  xl: "p-8"
};

const cardInteractive = {
  hover: "hover:shadow-xl hover:-translate-y-1 hover:border-neutral-8 transition-all duration-200",
  focus: "focus-within:ring-2 focus-within:ring-blue-8 focus-within:ring-opacity-50"
};
```

---

## 🎭 Specialized Components

### **Command Palette Component**
```typescript
interface CommandPaletteProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  placeholder?: string;
  emptyText?: string;
  categories: CommandCategory[];
}

interface CommandCategory {
  name: string;
  items: CommandItem[];
}

interface CommandItem {
  id: string;
  title: string;
  subtitle?: string;
  icon?: ReactNode;
  keywords?: string[];
  action: () => void;
  shortcut?: string[];
}

const commandPaletteStyles = {
  overlay: "fixed inset-0 bg-black/40 z-50 data-[state=open]:animate-in data-[state=closed]:animate-out data-[state=closed]:fade-out-0 data-[state=open]:fade-in-0",
  content: "fixed left-1/2 top-1/2 z-50 w-full max-w-lg -translate-x-1/2 -translate-y-1/2 rounded-lg border bg-white p-0 shadow-lg",
  input: "flex h-14 w-full rounded-t-lg border-b bg-transparent px-3 py-3 text-sm outline-none placeholder:text-neutral-9",
  list: "max-h-[300px] overflow-y-auto overflow-x-hidden",
  item: "relative flex cursor-default select-none items-center rounded-sm px-2 py-1.5 text-sm outline-none data-[selected]:bg-neutral-4 data-[selected]:text-neutral-12"
};
```

### **Certification Badge Component**
```typescript
interface CertificationBadgeProps {
  certification: {
    name: string;
    issuer: string;
    issueDate: string;
    expiryDate?: string;
    credlyUrl?: string;
    badgeImageUrl?: string;
    skills: string[];
    verified: boolean;
  };
  size: 'sm' | 'md' | 'lg';
  interactive?: boolean;
  showDetails?: boolean;
}

const badgeVariants = {
  container: {
    sm: "w-16 h-16",
    md: "w-24 h-24",
    lg: "w-32 h-32"
  },
  
  verified: "border-2 border-green-6 bg-green-1",
  unverified: "border-2 border-neutral-6 bg-neutral-1",
  
  interactive: {
    hover: "hover:scale-105 hover:shadow-lg hover:border-blue-6 transition-all duration-200",
    focus: "focus:ring-2 focus:ring-blue-8 focus:ring-opacity-50"
  },
  
  skills: "absolute -bottom-2 -right-2 bg-blue-9 text-white text-xs rounded-full w-6 h-6 flex items-center justify-center",
  
  expiry: {
    valid: "text-green-11",
    expiring: "text-yellow-11",
    expired: "text-red-11"
  }
};
```

### **Timeline Component**
```typescript
interface TimelineProps {
  items: TimelineItem[];
  orientation: 'vertical' | 'horizontal';
  variant: 'line' | 'dots' | 'cards';
  interactive?: boolean;
  sticky?: boolean;
}

interface TimelineItem {
  id: string;
  date: string;
  title: string;
  description: string;
  category?: 'corporate' | 'academic' | 'entrepreneurial';
  metrics?: { label: string; value: string }[];
  images?: string[];
  featured?: boolean;
}

const timelineStyles = {
  container: {
    vertical: "relative pl-8 space-y-8",
    horizontal: "flex space-x-8 overflow-x-auto pb-4"
  },
  
  line: "absolute left-4 top-0 h-full w-0.5 bg-neutral-6",
  
  node: {
    base: "absolute left-2 w-4 h-4 rounded-full border-4 bg-white",
    corporate: "border-blue-6",
    academic: "border-green-6", 
    entrepreneurial: "border-orange-6",
    featured: "w-6 h-6 left-1 border-8"
  },
  
  card: {
    base: "bg-white rounded-lg border border-neutral-6 p-6 shadow-sm",
    interactive: "hover:shadow-lg hover:border-neutral-8 cursor-pointer transition-all duration-200",
    featured: "ring-2 ring-blue-6 shadow-lg"
  }
};
```

---

## 🎨 Animation & Motion Tokens

### **Motion Design System**
```typescript
const motionTokens = {
  // Easing Functions
  easing: {
    ease: "cubic-bezier(0.25, 0.1, 0.25, 1)",
    easeIn: "cubic-bezier(0.4, 0, 1, 1)",
    easeOut: "cubic-bezier(0, 0, 0.2, 1)",
    easeInOut: "cubic-bezier(0.4, 0, 0.2, 1)",
    
    // Custom Easings
    bouncy: "cubic-bezier(0.68, -0.55, 0.265, 1.55)",
    smooth: "cubic-bezier(0.4, 0, 0.2, 1)",
    sharp: "cubic-bezier(0.4, 0, 0.6, 1)"
  },
  
  // Duration Scale
  duration: {
    instant: "0ms",
    fast: "150ms",
    normal: "200ms",
    slow: "300ms",
    slower: "500ms",
    slowest: "800ms"
  },
  
  // Common Animations
  animations: {
    // Fade
    fadeIn: "fade-in 200ms cubic-bezier(0, 0, 0.2, 1)",
    fadeOut: "fade-out 150ms cubic-bezier(0.4, 0, 1, 1)",
    
    // Slide
    slideInFromTop: "slide-in-from-top 200ms cubic-bezier(0, 0, 0.2, 1)",
    slideInFromBottom: "slide-in-from-bottom 200ms cubic-bezier(0, 0, 0.2, 1)",
    slideInFromLeft: "slide-in-from-left 200ms cubic-bezier(0, 0, 0.2, 1)",
    slideInFromRight: "slide-in-from-right 200ms cubic-bezier(0, 0, 0.2, 1)",
    
    // Scale
    scaleIn: "scale-in 200ms cubic-bezier(0, 0, 0.2, 1)",
    scaleOut: "scale-out 150ms cubic-bezier(0.4, 0, 1, 1)",
    
    // Specialized
    bounce: "bounce 500ms cubic-bezier(0.68, -0.55, 0.265, 1.55)",
    pulse: "pulse 1000ms cubic-bezier(0.4, 0, 0.6, 1) infinite",
    spin: "spin 1000ms linear infinite"
  }
};

// Framer Motion Presets
const motionPresets = {
  // Page Transitions
  pageTransition: {
    initial: { opacity: 0, y: 20 },
    animate: { opacity: 1, y: 0 },
    exit: { opacity: 0, y: -20 },
    transition: { duration: 0.2, ease: [0, 0, 0.2, 1] }
  },
  
  // Stagger Children
  staggerContainer: {
    animate: {
      transition: {
        staggerChildren: 0.1,
        delayChildren: 0.1
      }
    }
  },
  
  // Hover Interactions
  hoverLift: {
    whileHover: { y: -4, transition: { duration: 0.2 } }
  },
  
  // Tap/Click Feedback
  tapFeedback: {
    whileTap: { scale: 0.95, transition: { duration: 0.1 } }
  },
  
  // Scroll Reveals
  scrollReveal: {
    initial: { opacity: 0, y: 50 },
    whileInView: { opacity: 1, y: 0 },
    transition: { duration: 0.5, ease: [0, 0, 0.2, 1] },
    viewport: { once: true, margin: "-100px" }
  }
};
```

---

## 🎯 Component Usage Guidelines

### **Accessibility Standards**
```typescript
const a11yGuidelines = {
  // Color Contrast
  colorContrast: {
    normal: "4.5:1 minimum for normal text",
    large: "3:1 minimum for large text (18px+ or 14px+ bold)",
    nonText: "3:1 minimum for UI components and graphics"
  },
  
  // Focus Management
  focusManagement: {
    visible: "All interactive elements must have visible focus indicators",
    logical: "Focus order follows logical reading sequence",
    trapped: "Modal dialogs trap focus within",
    restored: "Focus returns to trigger element when modal closes"
  },
  
  // Keyboard Navigation
  keyboardNav: {
    reachable: "All functionality accessible via keyboard",
    shortcuts: "Standard shortcuts (Tab, Enter, Escape, Arrow keys)",
    bypass: "Skip links for main content navigation"
  },
  
  // Screen Reader Support
  screenReader: {
    labels: "All form inputs have associated labels",
    headings: "Proper heading hierarchy (h1, h2, h3...)",
    landmarks: "ARIA landmarks for major page sections",
    states: "Dynamic content changes announced"
  }
};
```

### **Responsive Behavior**
```typescript
const responsiveGuidelines = {
  // Breakpoint Strategy
  breakpoints: {
    mobile: { max: "767px", touch: true, density: "high" },
    tablet: { min: "768px", max: "1023px", touch: true },
    desktop: { min: "1024px", touch: false },
    wide: { min: "1440px" }
  },
  
  // Component Adaptations
  adaptations: {
    navigation: {
      mobile: "Hamburger menu with full-screen overlay",
      tablet: "Horizontal menu with dropdowns",
      desktop: "Full navigation with mega menus"
    },
    
    cards: {
      mobile: "Single column, full-width",
      tablet: "2-column grid with larger cards",
      desktop: "3-4 column grid, hover effects"
    },
    
    forms: {
      mobile: "Stacked labels, larger touch targets",
      tablet: "Mixed inline and stacked layouts",
      desktop: "Inline labels, compact spacing"
    }
  }
};
```

### **Theme Integration**
```typescript
const themeIntegration = {
  // Context-Aware Theming
  contextual: {
    corporate: {
      primary: "blue-9",
      accent: "blue-6",
      background: "cooler grays",
      personality: "professional, trustworthy"
    },
    
    academic: {
      primary: "green-9", 
      accent: "green-6",
      background: "neutral with green tints",
      personality: "scholarly, thoughtful"
    },
    
    entrepreneurial: {
      primary: "orange-9",
      accent: "orange-6", 
      background: "warm grays",
      personality: "dynamic, innovative"
    },
    
    civic: {
      primary: "purple-9",
      accent: "purple-6",
      background: "neutral with purple tints",
      personality: "trustworthy, inclusive"
    }
  },
  
  // Dark Mode Adaptations
  darkMode: {
    automatic: "Follows system preference by default",
    toggle: "Manual override available",
    preservation: "Choice remembered across sessions",
    adaptation: "All components adapt automatically"
  }
};
```

This comprehensive component design system provides the complete foundation for building consistent, accessible, and beautiful UI components throughout the portfolio website.
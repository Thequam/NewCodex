# Energy Pacing Timetable - Product Requirements Document (PRD)

## Product Overview
The Energy Pacing Timetable is a specialized calendar application designed for individuals with chronic conditions who need to manage their energy levels using the "Spoons Theory" framework. The app helps users plan activities based on their energy capacity and track energy expenditure throughout the week.

## Core Concept
Based on the Spoons Theory, where each "spoon" represents a unit of energy:
- 0 Spoons: Recharging/Rest activities (Grey)
- 1 Spoon: Very low energy activities (Green)
- 2 Spoons: Low energy activities (Bright Yellow)
- 3 Spoons: Medium energy activities (Orange)
- 4 Spoons: High energy activities (Red)

## Key Features

### 1. Calendar Views
- **Weekly View**: Shows 7 days with 2-hour time slots from 06:00 to 06:00 (24 hours)
- **Day View**: Detailed single-day view with larger time slots for easier mobile interaction
- **Month Picker**: Click on date text to open month navigation popup for quick historical date access

### 2. Activity Management
- **Activity Modal**: Click any time slot to add/edit activities
- **Custom Activities**: Users can create custom activities with spoon ratings
- **Activity Deletion**: Remove custom activities from dropdown with trash icon
- **Bulk Scheduling**: Schedule multiple instances of an activity across different time slots
- **Drag & Drop**: Move activities between time slots by dragging
- **Activity Categories**: Organize activities by type (Work, Personal, Health, etc.)

### 3. Energy Tracking & Visualization
- **Spoons Dashboard**: Real-time energy usage tracking with visual indicators
- **Energy Legend**: Color-coded guide showing spoon levels and meanings
- **Weekly Energy Overview**: Track total energy expenditure across the week
- **Energy Usage Guide**: Educational content about pacing and energy management

### 4. User Management
- **Multi-User Support**: Switch between different user profiles
- **User-Specific Data**: Each user has their own activities and settings
- **Default User**: "Kwame Default" user created automatically

### 5. Data Persistence & Management
- **Save State**: Manual save button to persist current timetable state
- **Reload Function**: Restore last saved state (renamed from "Repopulate")
- **Auto-Save**: Automatic saving to localStorage and server API
- **History System**: Undo functionality with 35-step history per week
- **Cross-Platform Sync**: Data syncs between localStorage and server

### 6. Navigation & Controls
- **Week Navigation**: Previous/Next week arrows
- **Day Navigation**: Previous/Next day arrows in day view
- **Date Jumping**: Click week text to open month picker for quick date selection
- **View Toggle**: Switch between Week and Day views
- **Refresh**: Clear all activities for current week
- **Undo**: Revert last change or restore after refresh

### 7. Settings & Customization
- **Theme Toggle**: Light/Dark mode support
- **Settings Modal**: Configure app preferences
- **Responsive Design**: Mobile-first design with desktop enhancements
- **Collapsible Sidebar**: Hide/show energy legend and drag activities panel

### 8. Drag Activities Panel
- **Pre-defined Activities**: Common activities with preset spoon values
- **Drag to Schedule**: Drag activities directly onto time slots
- **Visual Feedback**: Activities show spoon colors during drag operations

### 9. Technical Features
- **Next.js App Router**: Modern React framework with server-side rendering
- **TypeScript**: Full type safety throughout the application
- **Tailwind CSS**: Utility-first styling with custom design tokens
- **shadcn/ui**: High-quality UI component library
- **Responsive Grid**: Adaptive layout that works on all screen sizes
- **Accessibility**: ARIA labels, keyboard navigation, screen reader support

## User Workflows

### Primary Workflow: Planning a Week
1. User opens app and sees current week in weekly view
2. User clicks on time slots to add activities via Activity Modal
3. User selects activity from dropdown or creates custom activity
4. User assigns spoon rating (energy cost) to activity
5. User can bulk schedule recurring activities
6. Dashboard shows real-time energy usage tracking
7. User can drag activities to reschedule as needed
8. User saves state manually or relies on auto-save

### Secondary Workflow: Daily Management
1. User switches to Day view for detailed daily planning
2. User navigates between days using arrow buttons
3. User adds/modifies activities for specific day
4. User monitors energy levels through dashboard
5. User can undo changes or refresh if needed

### Tertiary Workflow: Historical Review
1. User clicks on week date text to open month picker
2. User navigates to previous weeks/months
3. User reviews past energy usage patterns
4. User can modify historical data if needed

## Technical Requirements

### Frontend
- Next.js 14+ with App Router
- React 18+ with TypeScript
- Tailwind CSS v4 with custom design tokens
- shadcn/ui component library
- Responsive design (mobile-first)
- Dark/Light theme support

### Data Storage
- localStorage for client-side persistence
- Server API for cross-device sync
- User-specific data isolation
- Activity history tracking (35 steps per week)

### Performance
- Optimized for mobile devices
- Smooth drag and drop interactions
- Fast navigation between views
- Efficient state management

### Accessibility
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- High contrast color schemes
- Focus management

## Success Metrics
- User engagement with energy tracking features
- Successful activity scheduling and management
- Data persistence reliability
- Cross-device synchronization accuracy
- User retention and daily active usage

## Future Enhancements
- Export functionality for data backup
- Integration with health tracking apps
- Notification system for energy management
- Advanced analytics and reporting
- Collaborative planning features
- Mobile app version

# Energy Pacing Timetable - Design System Documentation

## Typography

### Font Families
- **Primary Font**: Geist Sans (--font-geist-sans)
  - Used for: All body text, headings, UI elements
  - Implementation: `font-sans` class
  - Weights: Regular, Medium, Semibold

- **Monospace Font**: Geist Mono (--font-geist-mono)
  - Used for: Code, technical data, timestamps
  - Implementation: `font-mono` class

### Font Sizes & Hierarchy
- **Main App Text**: `text-xs font-semibold` (12px, 600 weight)
- **Headers**: `text-lg font-semibold` (18px, 600 weight)
- **Button Text**: `text-xs` (12px) - smaller for compact UI
- **Body Text**: Default Tailwind text sizes
- **Line Height**: `leading-relaxed` or `leading-6` for readability

## Color Palette

### Primary Colors (Light Mode)
- **Primary**: `oklch(0.55 0.22 200)` - Cyan blue
- **Primary Foreground**: `oklch(1 0 0)` - White
- **Secondary**: `oklch(0.75 0.15 70)` - Orange
- **Secondary Foreground**: `oklch(1 0 0)` - White

### Primary Colors (Dark Mode)
- **Primary**: `oklch(0.65 0.22 200)` - Brighter cyan
- **Primary Foreground**: `oklch(0.145 0 0)` - Dark background
- **Secondary**: `oklch(0.8 0.15 70)` - Brighter orange
- **Secondary Foreground**: `oklch(0.145 0 0)` - Dark background

### Background & Surface Colors (Light Mode)
- **Background**: `oklch(0.97 0 0)` - Off-white
- **Card**: `oklch(1 0 0)` - Pure white
- **Muted**: `oklch(0.94 0 0)` - Light grey
- **Border**: `oklch(0.9 0 0)` - Light border grey

### Background & Surface Colors (Dark Mode)
- **Background**: `oklch(0.145 0 0)` - Very dark grey
- **Card**: `oklch(0.145 0 0)` - Same as background
- **Muted**: `oklch(0.269 0 0)` - Medium dark grey
- **Border**: `oklch(0.269 0 0)` - Medium border grey

### Text Colors (Light Mode)
- **Foreground**: `oklch(0.3 0 0)` - Dark grey
- **Muted Foreground**: `oklch(0.5 0 0)` - Medium grey

### Text Colors (Dark Mode)
- **Foreground**: `oklch(0.985 0 0)` - Near white
- **Muted Foreground**: `oklch(0.708 0 0)` - Light grey

### Energy Level Colors (Spoons Theory)
**Light Mode:**
- **4 Spoons (High Energy)**: `oklch(0.55 0.22 29)` - Red
- **3 Spoons (Medium Energy)**: `oklch(0.75 0.15 70)` - Orange
- **2 Spoons (Low Energy)**: `#ffde21` - Bright Yellow
- **1 Spoon (Very Low Energy)**: `oklch(0.45 0.15 142)` - Green
- **0 Spoons (Recharge)**: `oklch(0.6 0 0)` - Grey

**Dark Mode:**
- **4 Spoons (High Energy)**: `oklch(0.65 0.22 29)` - Brighter red
- **3 Spoons (Medium Energy)**: `oklch(0.8 0.15 70)` - Brighter orange
- **2 Spoons (Low Energy)**: `#ffde21` - Same bright yellow
- **1 Spoon (Very Low Energy)**: `oklch(0.55 0.15 142)` - Brighter green
- **0 Spoons (Recharge)**: `oklch(0.7 0 0)` - Lighter grey

### Accent Colors
- **Accent**: `rgb(0, 145, 163)` - Teal (light mode)
- **Accent**: `oklch(0.55 0.15 142)` - Green (dark mode)
- **Destructive**: Red variants for delete/error states

## Layout & Spacing

### Container & Grid System
- **Main Container**: `container mx-auto px-4` - Centered with horizontal padding
- **Grid Layout**: `grid gap-6` with responsive columns
- **Calendar Grid**: `grid-cols-1 lg:grid-cols-4` - Single column mobile, 4 columns desktop
- **Sidebar**: Collapsible with `transition-all duration-300`

### Spacing Scale
- **Component Gaps**: `gap-6` (24px) for major sections
- **Element Gaps**: `gap-2` to `gap-4` (8px-16px) for related elements
- **Padding**: `p-4` (16px) for containers, `py-6` (24px) for sections
- **Margins**: Minimal use, prefer gap classes

### Border Radius
- **Base Radius**: `0.5rem` (8px)
- **Small Radius**: `calc(0.5rem - 4px)` (4px)
- **Large Radius**: `0.5rem` (8px)
- **Button Radius**: `rounded-md` (6px)

## Component Styling

### Buttons
- **Primary Button**: Cyan background with white text
- **Outline Button**: Border with transparent background
- **Size**: `size="sm"` for compact interface
- **Text**: `text-xs` for smaller, cleaner appearance
- **Hover States**: Defined via CSS variables

### Cards & Containers
- **Card Background**: White (light) / Dark grey (dark)
- **Border**: Subtle border using `border-border`
- **Shadow**: Minimal shadows, primarily for modals
- **Padding**: `p-4` to `p-6` depending on content

### Time Slots (Calendar)
- **Height**: `h-12` (48px) for adequate touch targets
- **Border**: `border-border` for grid lines
- **Hover**: `hover:bg-muted/50` for interaction feedback
- **Active State**: Energy color background based on spoon level

### Modals & Overlays
- **Backdrop**: Semi-transparent dark overlay
- **Modal Background**: Card color with border
- **Max Width**: Responsive sizing with `max-w-md` to `max-w-2xl`
- **Positioning**: Centered with proper z-index

### Navigation Elements
- **Header**: `border-b border-border bg-card` - Clean separation
- **Navigation Buttons**: Outline style with icons
- **Active States**: Primary color background
- **Icon Size**: `h-4 w-4` (16px) for consistency

## Interactive States

### Hover Effects
- **Buttons**: Background color transitions
- **Time Slots**: Subtle background color change
- **Drag Targets**: Visual feedback during drag operations

### Focus States
- **Keyboard Navigation**: `outline-ring/50` for accessibility
- **Form Elements**: Ring color matching theme

### Loading States
- **Skeleton Loading**: Muted background with animation
- **Button Loading**: Disabled state with spinner

## Responsive Design

### Breakpoints
- **Mobile First**: Base styles for mobile devices
- **Large Screens**: `lg:` prefix for desktop enhancements
- **Grid Adaptation**: Single column mobile, multi-column desktop

### Mobile Optimizations
- **Touch Targets**: Minimum 44px for accessibility
- **Font Sizes**: Readable on small screens
- **Spacing**: Adequate spacing for finger navigation
- **Collapsible Elements**: Sidebar can be hidden on mobile

## Animation & Transitions

### Transition Properties
- **Duration**: `duration-300` (300ms) for smooth interactions
- **Easing**: Default CSS easing functions
- **Properties**: `transition-all` for comprehensive transitions

### Specific Animations
- **Sidebar Toggle**: Smooth width and opacity transitions
- **Modal Appearance**: Fade in/out effects
- **Drag Operations**: Visual feedback during drag and drop

## Accessibility Features

### Color Contrast
- **WCAG Compliance**: All text meets minimum contrast ratios
- **Energy Colors**: Distinct colors that work for colorblind users
- **Dark Mode**: Maintains contrast in both themes

### Interactive Elements
- **Focus Indicators**: Clear focus rings for keyboard navigation
- **ARIA Labels**: Descriptive labels for screen readers
- **Semantic HTML**: Proper heading hierarchy and landmarks

## Implementation Notes

### CSS Custom Properties
- All colors defined as CSS custom properties in `:root`
- Dark mode variants in `.dark` selector
- Tailwind theme integration via `@theme inline`

### Utility Classes
- **Scrollbar Hide**: `.scrollbar-hide` for clean scrolling areas
- **Text Balance**: `text-balance` for optimal line breaks
- **Energy Colors**: Custom utility classes for spoon-level styling

### Component Consistency
- **shadcn/ui**: Base component library for consistency
- **Custom Extensions**: Energy-specific components built on shadcn base
- **Theme Integration**: All components respect light/dark mode

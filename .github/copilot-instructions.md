# ShoreSquad - Copilot Instructions

<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->

## Project Context
This is a modern, responsive web application for ShoreSquad - a beach cleanup coordination platform targeting young eco-activists. The app helps users rally their crews, track weather conditions, and organize beach cleanup events.

## Design System & Brand Guidelines

### Color Palette (Ocean-Inspired)
- **Primary Ocean Blue**: `#0284c7` - Main brand color
- **Deep Ocean**: `#0c4a6e` - Dark accents and text
- **Light Ocean**: `#38bdf8` - Highlights and hover states
- **Ocean Foam**: `#e0f2fe` - Light backgrounds
- **Sandy Yellow**: `#fbbf24` - Call-to-action accents
- **Coral Orange**: `#f97316` - Warning/error states
- **Sea Green**: `#059669` - Success states

### Typography
- **Primary Font**: Inter (body text, UI elements)
- **Heading Font**: Poppins (headings, logo)
- Mobile-first responsive approach

### Target Audience
- Young people (16-30 years old)
- Environmentally conscious
- Tech-savvy and social media active
- Values community and making impact

## Code Standards

### HTML
- Use semantic HTML5 elements
- Include proper ARIA labels and roles
- Maintain accessibility standards (WCAG 2.1 AA)
- Use BEM methodology for CSS classes when extending

### CSS
- Follow the existing custom property system (CSS variables)
- Use the established design tokens
- Mobile-first responsive design
- Maintain the ocean/beach theme in animations and interactions

### JavaScript
- ES6+ syntax and features
- Class-based architecture for components
- Performance-optimized (debouncing, intersection observers)
- Accessibility-focused (keyboard navigation, screen readers)
- Modular and maintainable code structure

## Key Features to Maintain
1. **Weather Integration**: Real-time weather display for beach conditions
2. **Interactive Maps**: Location-based cleanup coordination
3. **Social Features**: Squad formation and progress tracking
4. **Mobile Optimization**: Touch-friendly interface
5. **Accessibility**: Full keyboard navigation and screen reader support

## Development Guidelines
- Prioritize performance and accessibility
- Use progressive enhancement
- Maintain the fun, energetic tone in copy and interactions
- Test across mobile devices and browsers
- Keep animations smooth but respect `prefers-reduced-motion`

## When adding new features:
- Follow the established component architecture
- Use the existing color palette and typography scale
- Ensure mobile responsiveness
- Add appropriate ARIA labels and keyboard support
- Consider performance implications

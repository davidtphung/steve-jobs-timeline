# Claude Code Prompt: Steve Jobs Interactive Timeline Website

> Copy and paste this entire prompt into Claude Code to build the interactive timeline website.

---

## PROMPT

```
Build me a beautifully designed, fully interactive single-page website that presents the complete timeline of Steve Jobs' life, inventions, and legacy — from 1955 to 2011 and beyond into speculative "What Would He Build Today?" territory.

## Design Philosophy

This website should embody the design principles Steve Jobs himself championed. Think Apple keynote elegance meets modern interaction design. The site should feel like something that would earn approval from Nation Design Studio — refined, intentional, and deeply human.

### Visual Identity
- **Color Palette**: Dark mode primary. Use a deep space black (#0A0A0A) background with warm white (#F5F5F7) text, subtle gray (#86868B) for secondary content, and a signature blue (#0071E3) as the primary accent — inspired by apple.com's design language.
- **Typography**: Use Inter or SF Pro Display (with system font fallbacks). Titles at 48-72px with tight letter-spacing (-0.02em). Body at 17-19px with generous line-height (1.6). Use font-weight variations (300, 400, 600, 700) for hierarchy.
- **Spacing**: Generous whitespace everywhere. Sections should breathe. Use 120-160px vertical padding between major sections. Content max-width of 980px centered.

### Layout & Structure

Create these sections in order:

#### 1. Hero Section
- Full viewport height
- Animated text reveal: "If Steve Jobs Were Alive Today" fades in, followed by "What Would He Build?" sliding up
- Subtle particle animation or floating geometric shapes in the background (think Apple event stage)
- Scroll indicator (animated chevron) at bottom
- Apple-style frosted glass navigation bar that appears on scroll

#### 2. Interactive Timeline (Main Feature)
This is the centerpiece. Build a vertical timeline with these characteristics:

**Timeline Track:**
- A thin vertical line (#333) running down the center of the page
- Circular nodes at each milestone year, glowing with the accent color on hover
- The timeline should have "era" sections with distinct visual treatments:
  - **The Beginning (1976-1984)**: Warm amber tones
  - **The Gap Years (1985-1997)**: Muted, desaturated palette — visually communicate "wilderness"
  - **The Renaissance (1997-2007)**: Gradually brightening, building energy
  - **The Revolution (2007-2011)**: Full vibrant color, peak energy
  - **The Legacy (2011-Present)**: Ethereal, translucent treatment
  - **The Imagination (2025+)**: Glowing, futuristic, holographic feel

**Timeline Cards:**
- Alternate left and right of the center line
- Each card contains: Year (large, bold), Title, Description (2-3 sentences), Category tag
- Cards should have a subtle glass-morphism effect (backdrop-filter: blur, semi-transparent background)
- On hover: card lifts (translateY -4px), shadow deepens, border glows with era color
- On scroll into view: cards animate in from their respective sides (left cards slide from left, right from right) using Intersection Observer

**Timeline Events to Include:**
1955 - Born in San Francisco, California
1972 - Enrolls at Reed College (drops out after one semester, audits calligraphy class)
1974 - Works at Atari, travels to India seeking enlightenment
1976 - Co-founds Apple Computer with Steve Wozniak in the Jobs family garage. Apple I released.
1977 - Apple II launches — first mass-market PC with color graphics. Revenue: $770K
1980 - Apple IPO. Market value: $1.2 billion on day one. Jobs worth $256 million at age 25.
1984 - Macintosh launches. Famous "1984" Super Bowl ad directed by Ridley Scott. GUI for everyone. [VIDEO AVAILABLE]
1985 - Forced out of Apple. Founds NeXT, Inc. "Getting fired was the best thing that could have happened to me."
1986 - Buys Pixar from George Lucas for $10 million
1988 - NeXT Computer debuts at $6,500 — too expensive but technically revolutionary
1993 - NeXTSTEP OS pivots to software-only. The tech that would save Apple.
1995 - Toy Story released — first fully computer-animated feature film. Pixar IPO makes Jobs a billionaire.
1996 - Apple acquires NeXT for $429 million. Jobs returns as advisor.
1997 - Becomes interim CEO. Launches "Think Different" campaign. Kills Newton, reduces product line to 4. [VIDEO AVAILABLE]
1998 - iMac launches — translucent, colorful, no floppy drive. Sells 800,000 in first 5 months. [VIDEO AVAILABLE]
2001 - iPod: "1,000 songs in your pocket." iTunes launched. Apple retail stores open. [VIDEO AVAILABLE]
2003 - iTunes Store revolutionizes music industry. 1 million songs sold in first week. [VIDEO AVAILABLE]
2007 - iPhone announced: "An iPod, a phone, and an internet communicator." TIME's Invention of the Year. [VIDEO AVAILABLE]
2008 - App Store launches. iPhone 3G with GPS. The mobile ecosystem explodes. [VIDEO AVAILABLE]
2010 - iPad launches. "A magical and revolutionary product." 3 million sold in 80 days. [VIDEO AVAILABLE]
2011 - iCloud unveiled at WWDC (Jobs' final keynote). Siri introduced. Jobs passes October 5, age 56. [VIDEO AVAILABLE]

**Speculative Future Section (after 2011):**
Mark these as "What Jobs Might Build" with a distinct holographic/futuristic card style:
2025 - "The Invisible AI" — An AI system deeply integrated into hardware, not a chatbot. Anticipates needs, understands context, protects privacy. The "bicycle for the mind" fully realized.
2025 - "Spatial Canvas" — Spatial computing reimagined. Not a headset — lightweight AR glasses with all-day battery. Computing dissolves into the environment.
2026 - "HealthOS" — A personal health platform combining wearables, AI diagnostics, and preventive medicine. Makes your body's data as intuitive as checking the weather.
2026 - "EduVerse" — An interactive education platform that makes learning as addictive as social media. Personalized, visual, hands-on. "iPad for every child" evolved.
2027 - "The Privacy Machine" — An AI that runs entirely on-device. Your personal data never leaves your hardware. Intelligence without surveillance.

#### 3. Gap Years Deep Dive
- A special section between the timeline and the speculative section
- Split layout: NeXT on the left, Pixar on the right
- Parallax scroll effect
- Key insight: "The years in the wilderness made the genius"
- Show how NeXTSTEP became macOS, how Pixar taught storytelling

#### 4. Design Philosophy Section
- Large typography quotes from Jobs:
  - "Design is not just what it looks like. Design is how it works."
  - "Simple can be harder than complex."
  - "Stay hungry. Stay foolish."
- Each quote animates on scroll with a fade-and-scale effect
- Below quotes: a grid of design principles (Simplicity, Focus, Human-Centered, Intersection of Tech & Liberal Arts) with icons and brief descriptions

#### 5. Modern Design Standards
- Section on how Jobs' principles map to today's best practices
- Reference Nation Design Studio's approach to quality interaction design
- Cover: Human Interface Design guidelines, micro-interactions, accessibility, design systems
- Interactive cards that flip or expand on click to reveal more detail

#### 6. Stats Dashboard
- Key numbers in large, animated counters (count up on scroll):
  - "35 years of innovation"
  - "1 billion+ iPhones sold"
  - "$3 trillion company built"
  - "1 vision that changed everything"
- Numbers should animate counting up when they scroll into view

#### 7. Steve Jobs Video Archive Gallery
- A dedicated section showcasing all publicly available Steve Jobs videos
- Grid layout of video cards with thumbnail placeholders, titles, dates, and descriptions
- Categories: Keynotes, Interviews, Speeches, Documentaries
- Each card links to the YouTube/archive source
- Filter/tab system to browse by category
- Cards should match the glass-morphism style of the timeline
- Video data to include:

**Apple Keynotes (Stevenotes):**
1. Jan 24, 1984 — Macintosh Introduction (Apple Shareholders Meeting)
2. May 16, 1997 — WWDC 1997 (Return to Apple)
3. Aug 6, 1997 — Macworld Boston ("Think Different" debut)
4. Jan 8, 1998 — Macworld SF (iMac announcement)
5. Jan 5, 1999 — Macworld SF (Power Mac G3, iMac colors)
6. Jul 21, 1999 — Macworld NY (iBook introduction)
7. Jan 5, 2000 — Macworld SF ("One more thing..." Mac OS X preview)
8. Jan 9, 2001 — Macworld SF (iTunes, PowerBook Titanium)
9. May 21, 2001 — Apple Retail Store opening
10. Oct 23, 2001 — iPod Introduction ("1,000 songs in your pocket")
11. Jan 7, 2003 — Macworld SF (Safari, PowerBook 17")
12. Apr 28, 2003 — iTunes Music Store launch
13. Jan 6, 2004 — Macworld SF (iPod mini, GarageBand)
14. Jan 11, 2005 — Macworld SF (iPod shuffle, Mac mini)
15. Jun 6, 2005 — WWDC 2005 (Intel transition announcement)
16. Jan 10, 2006 — Macworld SF (MacBook Pro, Intel iMac)
17. Aug 7, 2006 — WWDC 2006 (Mac Pro, Leopard preview)
18. Jan 9, 2007 — Macworld SF (iPhone introduction — "reinvent the phone")
19. Jun 11, 2007 — WWDC 2007 (Safari for Windows)
20. Sep 5, 2007 — "The Beat Goes On" (iPod touch, iPhone price drop)
21. Jan 15, 2008 — Macworld SF (MacBook Air — "from an envelope")
22. Jun 9, 2008 — WWDC 2008 (iPhone 3G, App Store)
23. Sep 9, 2008 — "Let's Rock" (iPod nano 4th gen, Genius)
24. Jun 8, 2009 — WWDC 2009 (iPhone 3GS, Snow Leopard)
25. Sep 9, 2009 — "It's Only Rock and Roll" (iPod nano 5th gen with camera)
26. Jan 27, 2010 — iPad Introduction ("magical and revolutionary")
27. Jun 7, 2010 — WWDC 2010 (iPhone 4 — "Retina display")
28. Sep 1, 2010 — Apple Music Event (iPod nano 6th gen, Apple TV)
29. Mar 2, 2011 — iPad 2 Introduction (Yerba Buena)
30. Jun 6, 2011 — WWDC 2011 (iCloud, iOS 5, OS X Lion — Jobs' final keynote)

**Speeches:**
31. Jun 12, 2005 — Stanford University Commencement Speech ("Stay Hungry. Stay Foolish.")

**Interviews:**
32. May 30, 2007 — D5 Conference with Walt Mossberg & Bill Gates
33. Jun 1, 2010 — D8 Conference with Walt Mossberg & Kara Swisher (Jobs' last major public interview)
34. 1995 (released 2012) — "The Lost Interview" with Robert X. Cringely (70-min interview for PBS Triumph of the Nerds)

**Documentaries:**
35. 2011 — "Steve Jobs: One Last Thing" (PBS documentary)
36. 2015 — "Steve Jobs: The Man in the Machine" (Alex Gibney documentary)

#### 8. Footer
- Minimal, elegant
- "One more thing..." as a subtle easter egg
- Links to sources
- Built with love, inspired by Steve

### Interaction Design Requirements

Apply these quality interaction design principles throughout:

1. **Scroll-triggered animations**: Use Intersection Observer API. Elements reveal as user scrolls. Stagger animations for groups of elements (50-100ms delays).

2. **Micro-interactions**:
   - Timeline nodes pulse subtly when in viewport
   - Cards have hover states with smooth transitions (300ms ease)
   - Navigation items have underline animations
   - Scroll progress indicator at the top of the page

3. **Smooth scrolling**: CSS scroll-behavior: smooth. Navigation links scroll to sections.

4. **Responsive design**:
   - Desktop: centered timeline with alternating cards
   - Tablet: timeline shifts to left-aligned
   - Mobile: single column, timeline on left edge, all cards on right

5. **Performance**:
   - Use CSS transforms for animations (not layout properties)
   - Lazy load any images
   - Use will-change sparingly
   - Keep JavaScript minimal and vanilla (no frameworks needed)

6. **Accessibility**:
   - Semantic HTML (article, section, nav, header, footer, time)
   - ARIA labels on interactive elements
   - Keyboard navigation support
   - Reduced motion media query support
   - Sufficient color contrast (WCAG AA minimum)

### Technical Requirements

- **Single HTML file** with embedded CSS and JavaScript (no build tools needed)
- **No frameworks** — vanilla HTML, CSS, and JavaScript only
- **CSS**: Use custom properties (variables) for the color system and spacing scale
- **JavaScript**: Use Intersection Observer for scroll animations, requestAnimationFrame for counters
- **Fonts**: Import Inter from Google Fonts
- **Icons**: Use simple SVG icons inline (no icon libraries)

### Human Interface Design Touches

Channel Apple's Human Interface Guidelines:
- **Clarity**: Text is legible at every size. Icons are precise and clear.
- **Deference**: Fluid motion and crisp interface help users understand content without competing with it.
- **Depth**: Visual layers and realistic motion convey hierarchy and facilitate understanding.
- Transitions should feel natural — use cubic-bezier(0.4, 0, 0.2, 1) for most animations
- Interactive elements should have clear affordances
- Focus states should be visible and beautiful

### Quality Bar

This should look like it belongs on awwwards.com. Every pixel matters. Every interaction should feel intentional. The site should make someone say "Steve would have liked this."

Build the complete website as a single index.html file. Make it production-ready, responsive, and beautiful.
```

---

## How to Use This Prompt

1. Open **Claude Code** in your terminal (or use Claude with code execution)
2. Navigate to your project directory
3. Paste the entire prompt above (everything between the ``` markers)
4. Claude will generate a complete `index.html` file
5. Open the file in any modern browser

## Expected Output

A single `index.html` file (~2500-3500 lines) containing:
- Complete HTML structure with semantic markup
- Embedded CSS with custom properties, animations, and responsive breakpoints
- Embedded JavaScript for scroll animations, counters, video gallery filtering, and interactivity
- Google Fonts import for Inter typeface
- Inline SVG icons
- Video archive gallery section with category filters and video cards with placeholder thumbnails and external links

## Customization Ideas

After generating the base site, you can ask Claude Code to:
- Add a dark/light mode toggle
- Include actual photos (provide image URLs)
- Add a search/filter for timeline events
- Create a print-friendly stylesheet
- Add Open Graph meta tags for social sharing
- Deploy to GitHub Pages or Vercel
- Embed actual video thumbnails from YouTube (API integration)
- Create clickable links from timeline cards to corresponding videos in the archive
- Add a "Watch Video" overlay button on timeline cards with [VIDEO AVAILABLE] badge
- Build a video player modal that opens inline on the page
- Track video view analytics
- Add video transcripts and subtitles
- Create a "Curated Playlist" feature to play videos in sequence

## Design References

The prompt draws inspiration from:
- **Apple.com** — Dark mode elegance, typography, spacing
- **Nation Design Studio** — Quality interaction design, attention to craft
- **Apple Human Interface Guidelines** — Clarity, deference, depth
- **Steve Jobs' own philosophy** — Simplicity, focus, intersection of technology and liberal arts

# Cursor Website Clone

A desktop-first HTML & CSS recreation of the Cursor AI code editor landing page.

## Sections Recreated

1. **Top Navigation Bar** – Logo (cube icon), nav links (Features, Pricing, Blog, Docs, Forum, Careers), Sign in + Download CTAs
2. **Hero Section** – Badge announcement, headline, description, CTA buttons, full product screenshot mockup (sidebar, code editor with syntax highlighting, AI panel, chat panel)
3. **Trusted By / Logos** – Row of company names (OpenAI, Stripe, Shopify, Vercel, Replicate, Perplexity, a16z)
4. **Feature Sections (3 blocks)** – Two-column alternating layout:
   - Cursor Tab: Tab completion with ghost text mockup
   - ⌘K: Inline AI editor with diff view mockup
   - Chat: Codebase chat with file references mockup
5. **Feature Cards Section** – 3×2 grid of 6 feature cards (Agent Mode, GitHub, VS Code Compatible, Privacy Mode, Multi-model, Codebase Context)
6. **Testimonials** – 3×2 grid of quote cards from real-world developers
7. **Use Cases / Stories** – 4-card grid (Frontend, Backend, Indie hackers, Enterprise teams)
8. **Changelog / Updates** – Two-column layout with date, badge, title, and description for 5 recent updates
9. **Team / About** – Visual panel with stats + text description and CTA
10. **Final CTA** – Full-width section with large heading and download button
11. **Footer** – Brand column with social links, 4 link columns, legal footer bar

## Fonts Used

- **Geist** – Primary UI font (weights: 300–900) via Google Fonts
- **Geist Mono** – Monospace font for code blocks (weights: 300–600) via Google Fonts

Geist is the closest publicly available substitute for Cursor's custom Waldenburg typeface.

## Colors Used

| Token           | Hex          | Usage                               |
|-----------------|--------------|-------------------------------------|
| Background 0    | `#000000`    | Main page background                |
| Background 1    | `#080808`    | Alt section backgrounds             |
| Background 2    | `#0f0f0f`    | Editor/sidebar areas                |
| Background 3    | `#141414`    | Cards, panels                       |
| Background 4    | `#1a1a1a`    | Elevated elements, inputs           |
| Background 5    | `#222222`    | Highest-elevation elements          |
| Text 0          | `#ffffff`    | Headings, primary text              |
| Text 1          | `#e8e8e8`    | Body text                           |
| Text 2          | `#a3a3a3`    | Secondary/descriptive text          |
| Text 3          | `#525252`    | Muted, disabled, footer             |
| Border          | `rgba(255,255,255,0.08)` | Subtle borders             |
| Code: Keyword   | `#c792ea`    | JS/TS keywords                      |
| Code: Function  | `#82aaff`    | Function names                      |
| Code: String    | `#c3e88d`    | String literals                     |
| Code: Variable  | `#f07178`    | Variables                           |
| Code: Type      | `#ffcb6b`    | TypeScript types                    |
| Green accent    | `#22c55e`    | Status dot, success indicators      |

## Technical Details

- Pure HTML5 + CSS3
- No JavaScript, no frameworks, no Tailwind
- Desktop-only layout
- Google Fonts: Geist + Geist Mono
- Inline SVG icons throughout (no external icon library)
- CSS custom properties for all design tokens
- Semantic HTML elements throughout

## File Structure

```
cursor-clone/
├── index.html    # Main HTML
├── style.css     # All styles
└── README.md     # This file
```

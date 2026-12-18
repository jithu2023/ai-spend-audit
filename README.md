# AI Spend Audit

**Stop overpaying on AI tools. Get actionable savings in 60 seconds.**

AI Spend Audit is a free web app that analyzes your company's AI tool spending and shows exactly where you're wasting money. It supports 9 major AI tools (Cursor, GitHub Copilot, Claude, ChatGPT, Gemini, Windsurf, and APIs) and provides personalized savings recommendations with an optimization score.

## Screenshots

### Desktop Application

| Form Page | Results Page |
|-----------|--------------|
| <img src="https://raw.githubusercontent.com/jithu2023/ai-spend-audit/main/public/screenshot-1-form.png" width="400"> | <img src="https://raw.githubusercontent.com/jithu2023/ai-spend-audit/main/public/screenshot-2-results.png" width="400"> |

### Mobile Responsive

<img src="https://raw.githubusercontent.com/jithu2023/ai-spend-audit/main/public/screenshot-3-mobile.png" width="300">

### PDF Report & Sharing

| PDF Report | Shared Link (Incognito) |
|------------|-------------------------|
| <img src="https://raw.githubusercontent.com/jithu2023/ai-spend-audit/main/public/screenshot-4-pdf.png" width="400"> | <img src="https://raw.githubusercontent.com/jithu2023/ai-spend-audit/main/public/screenshot-5-share.png" width="400"> |

### Email Confirmation

<img src="https://raw.githubusercontent.com/jithu2023/ai-spend-audit/main/public/screenshot-6-email.png" width="500">

*Users receive a professional email with savings summary and shareable report link*

## Live Demo

🔗 **Live URL:** [https://ai-spend-audit-hazel-seven.vercel.app](https://ai-spend-audit-hazel-seven.vercel.app)

## Quick Start

```bash
# Clone the repository
git clone https://github.com/jithu2023/ai-spend-audit.git
cd ai-spend-audit

# Install dependencies
npm install

# Set up environment variables
# Copy .env.example to .env.local and add your keys:
# - NEXT_PUBLIC_SUPABASE_URL
# - NEXT_PUBLIC_SUPABASE_ANON_KEY
# - RESEND_API_KEY (for email)

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Features

- ✅ **9 AI Tools Supported**: Cursor, GitHub Copilot, Claude, ChatGPT, Gemini, Windsurf, Anthropic API, OpenAI API
- ✅ **Smart Audit Engine**: Detects team plan overpayment, redundant tools, API vs subscription savings
- ✅ **Optimization Score**: 0-100 score showing how optimized your spending is
- ✅ **Smart Summary Generator**: Personalized audit insights using rule-based LLM (always works, no API dependency)
- ✅ **PDF Export**: Download professional report
- ✅ **Shareable URLs**: Each audit gets unique link with OG tags
- ✅ **Email Capture & Confirmation**: Save audits to Supabase + receive professional email report
- ✅ **Rate Limiting**: 20 requests/minute for API protection
- ✅ **19 Passing Tests**: Comprehensive test coverage

## Key Decisions & Trade-offs

1. **Removed per-tool seats field** - Simpler UX vs precise tracking. Most founders know total cost, not per-seat breakdown. User interviews confirmed this trade-off was correct.

2. **Fallback LLM over Anthropic API** - 100% uptime and $0 cost vs slightly more natural language. Reliability wins for MVP. The fallback still generates personalized summaries using audit data.

3. **LocalStorage for form persistence** - No backend complexity vs device-specific data. Acceptable for a single-user tool where users don't need cross-device sync.

4. **No user accounts** - Viral growth vs repeat visits. Shareable links drive more traffic than returning users. Viral coefficient >1 is more valuable than retention for this tool.

5. **jsPDF over @react-pdf/renderer** - Turbopack compatibility vs richer styling. Working export > broken feature. jsPDF works reliably with Next.js.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 15 (App Router) + Tailwind CSS + shadcn/ui |
| Backend | Next.js API routes + Supabase (PostgreSQL) |
| Email | Resend API (free tier, 3,000 emails/month) |
| PDF | jsPDF + jspdf-autotable |
| Testing | Vitest (19 tests) |
| Deployment | Vercel |

## Architecture

See [ARCHITECTURE.md](./ARCHITECTURE.md) for system diagram and scaling plan.

## Testing

```bash
# Run all tests
npm test

# Test coverage: 19 tests covering audit engine logic
```

## Deployment

The app is deployed on Vercel. Push to `main` branch to trigger automatic deployment.

```bash
git push origin main
```

---

*Built for Credex Web Development Intern Assignment - Round 1*

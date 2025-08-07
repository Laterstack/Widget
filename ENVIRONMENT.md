# Environment Variables

This document describes the environment variables required for the Laterstack application.

## Required Environment Variables

Create a `.env.local` file in the root directory with the following variables:

### Anthropic Claude API
```env
ANTHROPIC_API_KEY=your_claude_api_key_here
```
- **Purpose**: Used for AI-powered news analysis and RSS feed processing
- **How to get**: Sign up at [Anthropic Console](https://console.anthropic.com/) and create an API key
- **Required**: Yes (for AI analysis features)

### Notion Integration
```env
NOTION_API_KEY=your_notion_secret_here
NOTION_DATABASE_ID=your_notion_database_id_here
```
- **Purpose**: Store analyzed stories in a Notion database
- **How to get**: 
  1. Create a Notion integration at [Notion Developers](https://developers.notion.com/)
  2. Get the database ID from your Notion database URL
- **Required**: No (optional feature)

### Mercury Parser API (Optional)
```env
MERCURY_API_KEY=your_mercury_api_key_here
```
- **Purpose**: Full article scraping for RSS feeds that truncate content
- **How to get**: Sign up at [Mercury Parser](https://mercury.postlight.com/)
- **Required**: No (optional feature)

## Example .env.local File

```env
# AI Analysis
ANTHROPIC_API_KEY=sk-ant-api03-...

# Notion Integration
NOTION_API_KEY=secret_...
NOTION_DATABASE_ID=12345678-90ab-cdef-1234-567890abcdef

# Optional: Full Article Scraping
MERCURY_API_KEY=your_mercury_key_here
```

## Notion Database Schema

Your Notion database should have the following properties:

- **Name** (Title): Story title
- **Summary** (Rich Text): Story summary
- **Winners** (Rich Text): List of winners
- **Losers** (Rich Text): List of losers
- **Outcome** (Select): Win-Win, Win-Lose, Lose-Lose, Neutral
- **Prompt** (Rich Text): Critical thinking prompt
- **Source** (URL): Original article URL
- **Category** (Select): News, Startups, Productivity, Quantum
- **Confidence** (Select): high, medium, low

## RSS Feed Configuration

The application comes pre-configured with RSS feeds for different categories:

### Sensational Tech
- TechCrunch
- The Verge
- Wired
- Engadget

### Startups
- VentureBeat
- PitchBook
- Crunchbase
- TechStars

### Quantum Computing
- Quantum Journal
- Nature Quantum Information
- Science News

### Productivity Tools
- Notion Blog
- Atlassian Blog
- Zapier Blog
- Product Hunt

You can modify these feeds in `src/app/api/rss/route.ts`.

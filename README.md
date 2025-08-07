# Laterstack - AI-Enhanced Tech News Analysis

An AI-enhanced RSS aggregator that goes beyond simple news collection. This system analyzes real-time tech news stories across four core categories — sensational tech, startups, quantum, and productivity — and applies an intelligent reasoning engine to extract meaning, causality, and consequence.

## Features

### Core Functionality
- **Content Ingestion Engine**: Automatically pulls technology news from trusted sources
- **AI Reasoning and Analysis**: Breaks down each news story using structured AI logic
- **Structured Summary Output**: Displays analyzed stories in a consistent, easy-to-read format
- **Category Browsing and Filtering**: Help readers explore content based on interests
- **Critical Thinking Prompt Generator**: Challenges readers to think more deeply about each news item
- **Bias Mitigation and Transparency**: Makes it obvious when stories lack clarity or have concerns

### Current Implementation
- **Header Component**: Search functionality, navigation, and action buttons
- **RSS Feed Widget**: Displays news stories with AI analysis
- **Footer Component**: Branding and navigation links
- **API Integration**: RESTful API for fetching and filtering news data
- **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

- **Frontend**: Next.js 14, React, TypeScript
- **Styling**: Tailwind CSS
- **API**: Next.js API Routes
- **Deployment**: Ready for Vercel deployment

## Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd laterstack-next
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
laterstack-next/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   └── rss/
│   │   │       └── route.ts          # RSS API endpoint
│   │   ├── globals.css               # Global styles
│   │   ├── layout.tsx                # Root layout
│   │   └── page.tsx                  # Main page
│   └── components/
│       ├── Header.tsx                # Header component
│       ├── Footer.tsx                # Footer component
│       ├── RSSFeedWidget.tsx         # Main RSS feed widget
│       └── LaterstackWidget.tsx      # Combined widget
├── public/                           # Static assets
└── package.json
```

## API Endpoints

### GET /api/rss
Fetches RSS feed data with optional filtering.

**Query Parameters:**
- `category` (optional): Filter by category
- `outcome` (optional): Filter by outcome type

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "id": "1",
      "title": "Story Title",
      "summary": "Story summary",
      "winners": ["Winner 1", "Winner 2"],
      "losers": ["Loser 1"],
      "outcome": "Win-Lose",
      "funding": "Funding info",
      "prompt": "Critical thinking prompt",
      "source": "https://source.com",
      "publishedAt": "2024-01-15T10:00:00Z",
      "category": "Sensational Tech",
      "confidence": "high"
    }
  ],
  "total": 1
}
```

## Next Steps

### Phase 1: RSS Integration
- [ ] Implement actual RSS feed parsing
- [ ] Add support for multiple RSS sources
- [ ] Implement content deduplication
- [ ] Add keyword-based filtering

### Phase 2: AI Analysis
- [ ] Integrate with Claude API for story analysis
- [ ] Implement Named Entity Recognition (NER)
- [ ] Add cause-and-effect analysis
- [ ] Create stakeholder impact mapping

### Phase 3: Advanced Features
- [ ] Add user authentication
- [ ] Implement story bookmarking
- [ ] Create admin dashboard
- [ ] Add export functionality

### Phase 4: Embedding & Distribution
- [ ] Create embeddable widgets
- [ ] Add Notion integration
- [ ] Implement Super.so compatibility
- [ ] Add API rate limiting

## Environment Variables

Create a `.env.local` file with the following variables:

```env
# API Keys (for future implementation)
ANTHROPIC_API_KEY=your_claude_api_key
MERCURY_API_KEY=your_mercury_key
NOTION_API_KEY=your_notion_secret
NOTION_DATABASE_ID=your_notion_db_id
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For questions or support, please open an issue on GitHub.

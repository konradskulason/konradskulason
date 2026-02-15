# GCDT — Claude Code Project Setup Guide
## Step 1: Create Your Project Folder
Open your terminal and create a dedicated workspace:
```bash
# Create project folder
mkdir -p ~/Projects/gcdt
cd ~/Projects/gcdt
# Create subfolders for organized work
mkdir -p content/blog
mkdir -p content/tours
mkdir -p content/guides
mkdir -p scripts
mkdir -p exports
mkdir -p assets
```
**Folder structure:**
```
~/Projects/gcdt/
├── CLAUDE.md          ← Project brain (Claude Code reads this automatically)
├── content/
│   ├── blog/          ← Blog post drafts (markdown)
│   ├── tours/         ← Tour descriptions & copy
│   └── guides/        ← Travel guide content
├── scripts/           ← Automation scripts (CMS updates, data exports, etc.)
├── exports/           ← Reports, CSVs, generated files
└── assets/            ← Images, logos, brand assets
```
## Step 2: Drop In Your CLAUDE.md
Copy the CLAUDE.md file (provided alongside this guide) into your project root:
```bash
# It should be at this path:
~/Projects/gcdt/CLAUDE.md
```
Every time you run `claude` from this folder, it will read the CLAUDE.md
and have full context about GCDT — no re-explaining needed.
## Step 3: First Session — Test It Out
```bash
cd ~/Projects/gcdt
claude
```
Try these starter prompts to verify everything works:
### Prompt 1: Confirm Context
```
> What do you know about this project?
```
Claude Code should reference GCDT, Webflow, Birkimelur, Client-First, etc.
### Prompt 2: Generate Content
```
> Write a 600-word SEO blog post targeting "best time to visit golden circle iceland".
  Save it to content/blog/best-time-golden-circle.md
```
### Prompt 3: Create a Script
```
> Write a Node.js script that uses the Webflow API to list all published items
  in the Tours collection. Save it to scripts/list-tours.js.
  Use site ID 631c6893d44a438a12864ac4.
  Don't include an API key — I'll set it as an environment variable.
```
### Prompt 4: Generate a Report
```
> Create a competitive analysis comparing our tour pricing against
  Guide to Iceland, Arctic Adventures, and Reykjavik Excursions
  for Golden Circle day tours. Save as exports/competitor-pricing.md
```
## Step 4: Set Up Environment Variables (Optional)
If you plan to use Webflow API scripts or other integrations:
```bash
# Add to ~/.zshrc or ~/.bashrc
export WEBFLOW_API_TOKEN="your-webflow-api-token-here"
export BOKUN_API_KEY="your-bokun-key-here"
```
Get your Webflow API token from:
Webflow Dashboard → Site Settings → Integrations → API Access
## Step 5: Useful Workflows
Here are ready-to-use prompt templates for your daily COO work:
### Content Production
```
> Write a tour description for a new "Volcano & Glacier Combo Tour" priced at
  ISK 34,900. It departs from Reykjavik at 08:00, lasts 10 hours, and is a
  small group tour. Follow the same format as our existing tour pages.
  Save to content/tours/volcano-glacier-combo.md
```
### SEO Audit
```
> Fetch the homepage of goldencircledaytours.is and analyze the SEO:
  - Title tag and meta description
  - H1/H2 structure
  - Internal linking
  - Missing alt text on images
  - Schema markup
  Save the audit report to exports/seo-audit.md
```
### Email Marketing
```
> Create a 3-email sequence for customers who booked a Golden Circle tour
  but haven't left a TripAdvisor review yet. Tone: warm, personal.
  Include subject lines. Save each email to content/emails/
```
### Webflow CMS Bulk Operations
```
> Write a script that reads tour-data.csv and creates new collection items
  in the Tours collection via Webflow API. Map CSV columns to CMS fields.
  Save to scripts/import-tours.js
```
### Monthly Reporting
```
> Create a monthly operations report template for GCDT with sections for:
  bookings summary, revenue by tour type, website traffic highlights,
  TripAdvisor review count, and action items. Save as exports/monthly-report-template.md
```
### Social Media
```
> Create 2 weeks of Instagram captions (14 posts) promoting our top 4 tours.
  Mix between: tour highlights, customer testimonials, Iceland facts,
  and seasonal urgency. Include hashtag suggestions.
  Save to content/social/instagram-2-weeks.md
```
## Step 6: MCP Server Integration (Advanced)
Since you're already working with OpenClaw and MCP servers, you can extend
Claude Code with direct integrations. Create a `.mcp.json` in your project root:
```json
{
  "mcpServers": {
    "webflow": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-webflow"],
      "env": {
        "WEBFLOW_API_TOKEN": "your-token"
      }
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "your-bot-token"
      }
    }
  }
}
```
This lets Claude Code interact directly with Webflow and Slack from the terminal.
## Tips Specific to GCDT
1. **Icelandic characters** — Always tell Claude Code to preserve Þ, ð, á, é, í,
   ó, ú, ý, æ, ö in content. Add a note in prompts if generating Icelandic text.
2. **Seasonal awareness** — Mention the current season in prompts. Tour availability
   and pricing change between summer (Jun–Aug) and winter (Nov–Mar).
3. **Client-First naming** — When generating any CSS classes or Webflow structures,
   always specify "use Client-First naming conventions."
4. **Price source of truth** — Tour prices in Webflow CMS should match Bókun.
   When creating scripts, always pull from Bókun API as the canonical source.
5. **Mobile-first** — 70%+ of traffic is mobile. Always specify mobile-first
   when requesting design or layout work.
6. **Multi-currency** — Content should reference ISK prices but note that the
   site displays USD/EUR/GBP equivalents via currency switcher.

# Social Radar: a daily competitor and trend briefing, written by AI

**The problem:** an agency social team for a regulated financial brand spent the first hour of every day reading competitor pages, news and trend blogs, then writing a WhatsApp update for the client. The update was inconsistent and often went out late.

**What I built:** a dashboard laid out like a newspaper's morning page. Every morning a scheduled Claude task does the research and rewrites one `data.json` file. The page shows:

- **Headline finding** for the day plus three recommended moves for the week
- **Theme-mix chart** showing what competitors talked about, split by region
- **Competitor pulse:** every tracked post, launch or PR item, filterable by region and theme, each with "our angle"
- **What's working and what isn't**
- **Post ideas for today:** each idea has a hook, format, execution, effort and a compliance note, plus a copy button
- **Trends table** with a brand-fit call (High / Medium / Low / Skip)
- **Content IPs:** competitors' recurring series and proposed series of our own
- **A WhatsApp summary** ready to paste into the client group

> This repo is a demo. All brands and data are fictional; the live version ran for a real wealth-management client.

## Why it matters

| Before | After |
|---|---|
| ~1 hr of manual scanning per day | Ready at 7:30 am, before the team logs on |
| Ad-hoc ideas | Ideas tied to competitor gaps and trends, each with a compliance note |
| Varying WhatsApp updates | One consistent, copy-ready summary |

## How it works

```
Scheduled Claude task (weekdays, 7:00 IST)
   ├─ web research: competitor sites, press, LinkedIn/Instagram pages, trend blogs
   ├─ classify each item → group, theme, format, platform
   ├─ write the brief, ideas, trends and WhatsApp text
   └─ rewrite data.json  ──►  index.html renders it (no build step)
```

- `index.html`: one static page with no framework. It reads `data.json`, works on mobile, and supports light and dark mode.
- `data.json`: the full schema with sample data.
- `refresh-prompt.md`: the prompt the scheduled task runs each morning.

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or turn on **GitHub Pages** (Settings → Pages → deploy from `main`) to get a shareable link.

## Adapting it to another brand

1. Edit `brand`, `groups` (competitor peer groups) and `themes` in `data.json`.
2. Put the competitor list, brand rules (for example "no stock imagery" or "no AI-looking visuals") and compliance regime into `refresh-prompt.md`.
3. Schedule the prompt as a daily task in Claude (or any agent that can browse the web and write files).

**Skills shown:** competitive intelligence · social strategy · AI agent workflow design · prompt design · data-driven reporting

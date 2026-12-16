# AIA Platform Control Board

Interactive snapshot dashboard for METRO's AI & Automation (AIA) Platform — mapping strategic KPIs, Jira epics, squads, tickets, and Confluence documentation.

## Repository Structure

```text
aia-platform-control-board/
├── index.html          # Main application layout and markup
├── css/
│   └── styles.css      # Tactile UI styling, responsive layout, and animations
├── js/
│   ├── data.js         # Single PLATFORM_DATA snapshot object (replace to refresh data)
│   └── app.js          # Filtering, SVG workflow graph, squad Kanban board, and guided tour
├── .gitignore          # Standard OS and editor ignores
└── README.md           # Setup and GitHub Pages deployment instructions
```

## Updating Board Data

All board metrics, KPIs, epics, tickets, and links live in `js/data.js` inside the `PLATFORM_DATA` object. Update `js/data.js` and push to refresh the board without touching any layout or logic code.

## Deploying to GitHub Pages

1. Create a new repository on GitHub and upload all files from this folder (keeping the `css/` and `js/` subdirectories intact).
2. Go to **Settings > Pages** in your GitHub repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select your default branch (`main`) and folder (`/ (root)`), then click **Save**.
5. Your live control board URL will appear at the top of the Pages settings within a minute.

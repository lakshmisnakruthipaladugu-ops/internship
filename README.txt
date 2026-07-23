HOW TO RUN THIS PROTOTYPE
=========================

You have two options. Both show the exact same visualizer. The only
difference is which one satisfies the brief's literal file-naming
requirement (git_nodes.json, agent_nodes.json, cloud_run_nodes.json).

OPTION 1 — Just double-click architecture-visualizer.html
-----------------------------------------------------------
Works instantly, no setup. But your browser will quietly block it from
reading the separate files in the /data folder (a security rule about
local files called CORS). The app notices this and automatically falls
back to a built-in backup copy of the same data, so nothing looks broken
— you just won't technically be using the three named JSON files.

OPTION 2 — Host it (recommended before you submit)
-----------------------------------------------------------
Go to https://app.netlify.com/drop and drag the WHOLE FOLDER
(architecture-visualizer.html + the data folder together) onto the page.
Netlify gives you a free live link in about 10 seconds. When it's hosted
like this, the browser restriction disappears, and the app genuinely
loads git_nodes.json, agent_nodes.json, and cloud_run_nodes.json exactly
as the brief names them. This is also the version you should send as
your submission link — a URL is easier for the reviewer to open than a
downloaded file.

Either way, open your browser's DevTools console (press F12, click
"Console") and you'll see one of these two lines confirming which mode
you're in:
  "Loaded live mock data files from /data"
  "Using built-in fallback data (data files not reachable from file://)."

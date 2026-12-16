PUFF CHRISTMAS EVENTS – LANDING PAGE
=====================================

WHAT'S IN HERE
- index.html   The whole page (Overview + Challenge tab + Lucky Draw tab). All images are built in.
- videos/      Put the daily Lucky Draw recordings here.


PUT IT ONLINE (GitHub Pages, one time)
1. On GitHub, create a new public repository, e.g. "puff-christmas-2026".
2. Click "Add file" > "Upload files", drag in index.html and the videos folder, then click "Commit changes".
3. Go to Settings > Pages. Under "Branch", choose "main" and "/ (root)", then click Save.
4. After about 1 minute the page is live at:  https://<your-github-name>.github.io/puff-christmas-2026/
5. Open the link on a phone, inside the app's in-app browser, before sending it out.


GOOGLE SHEET (leaderboard, daily winners, Lucky Draw)
Sheet: https://docs.google.com/spreadsheets/d/1pq9a4ik7MOohwbTAMEZQNRPyoe2LH7-NUWlcTbzNk_U

One-time setup:
- File > Import > Upload "Puff Christmas Sheet Template.xlsx" > "Insert new sheet(s)".
  This adds the tabs: Leaderboard, Welcome Puff, Lucky Puff, Lucky Draw Winners, How to use.
- Share > General access > "Anyone with the link" > Viewer

Every day:
- Leaderboard tab: leaderboard (A–C) and yesterday's Daily Top 3 (E–H).
- Welcome Puff / Lucky Puff tabs: the draw lists for yesterday's orders.
- Run the Lucky Draw tool (internal, not in this repo): Load lists > Start draw.
  It records the video and gives winner rows: paste them into the "Lucky Draw Winners" tab.
- Upload the video to the videos folder, named by the ORDER date:  videos/2026-12-17.mp4
The page picks up sheet changes by itself. No need to edit index.html.


PREVIEW OTHER STATES (for the team only)
Add one of these to the end of the link:
  ?preview=before    ?preview=live    ?preview=ended
Sample names are shown in preview mode only. Customers never see them.


EVENT SETTINGS
All dates, prizes and rules are in the "EDIT HERE" block near the bottom of index.html.
Dates are set in Nigeria time; each visitor sees them in their own local time.

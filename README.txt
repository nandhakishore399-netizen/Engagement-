NANDAKISHOR & MAHIMA — ENGAGEMENT WEBSITE

1. Extract this ZIP on your laptop.
2. Create a new spreadsheet at https://sheets.google.com/create.
   Name it Nandakishor & Mahima – Engagement Manager.
3. Open Extensions > Apps Script. Replace the default code with the
   contents of Engagement_Google_Sheets.gs. Save, select setup, click
   Run and approve permissions. Refresh the spreadsheet.
4. In Apps Script select Deploy > New deployment > Web app.
   Execute as: Me. Who has access: Anyone (if permitted by your account).
   Deploy and copy the web app URL ending in /exec.
5. Open index.html in a text editor. Find const ENDPOINT=''; and paste
   the new URL between the quotes. Save. Do not change other code.
6. Upload ONLY these five files to the root of your existing GitHub
   repository Engagement- (main branch), replacing the old versions:
   index.html, temple.webp, couple.webp, krishna-radha.webp, music.mp3.
   Commit changes and wait for GitHub Pages deployment.
   Do not upload the Apps Script or README to the public website.
7. Open https://nandhakishore399-netizen.github.io/Engagement-/ in a
   private browser tab. Check design, languages, flute and music.
8. In Guests, enter a test guest name in column B, phone with country
   code in C, and invitation type in D. Use Engagement > Generate links.
   Open the personalised link in column E and submit a test RSVP.
   Verify Responses, Guests and Dashboard. Test a changed RSVP too.
9. Optionally enter notification emails in Settings B3 and B4.
10. Keep the old spreadsheet and website backup until testing succeeds.
    Transfer any existing guest records before retiring the old sheet.
    Old personalised IDs may not work with the new spreadsheet unless
    migrated. Generate new links or preserve IDs during migration.

Notes: The RSVP endpoint is intentionally blank until deployment.
Live Google integration has not yet been tested. Browser autoplay may
require tapping Open Invitation. Use music only with appropriate rights.

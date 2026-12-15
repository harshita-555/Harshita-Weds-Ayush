V13 — RSVP setup
1. Create a private Google Sheet. Open Extensions > Apps Script.
2. Paste RSVP_Backend.gs into Code.gs and save. Run setup once and grant requested permissions. This creates RSVP Responses with the columns, including the Pachmarhi guest count and hidden token hashes.
3. Deploy > New deployment > Web app. Execute as Me; Who has access: Anyone (if your Google account permits it). Copy the /exec URL.
4. In index.html replace const ENDPOINT="" with const ENDPOINT="YOUR /exec URL". Save. Keep the Google Sheet private. Deploy ONLY index.html and cards/ to your static host (not the setup files).
5. On the hosted HTTPS website, submit a test RSVP, verify its row, and use the private revision link to update it. Verify same row changes. Delete the test response. Until configured the form explicitly says preview only. If confirmation times out, check the sheet before retrying.
Public forms may receive spam; the script has validation and a honeypot but no CAPTCHA. Revision links are bearer secrets; guests must keep them private. Do not publish the spreadsheet. Use a new private response sheet for V13 if you previously deployed an older backend. No celebration selection or Indore guest count is collected. No live deployment or mobile tests have been performed.

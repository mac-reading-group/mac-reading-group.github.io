# MAC Reading Group website

## Update a session

1. Open index.html in the repository and select the pencil (Edit this file). Find "sessions" inside the group-data block. For a local preview first, make the same edits in a plain-text editor and open the file in a browser.
2. Copy one complete session object, including its opening and closing braces. Put a comma between adjacent objects. Dates can be entered in any order. For example:

   {
     "start": "2027-01-19T17:00:00-08:00",
     "title": "Your session title",
     "speakers": [{"name": "Speaker name", "role": "Role, affiliation"}],
     "abstract": "A short description of the discussion."
   }

3. Use the session's local date and time in 24-hour format plus its UTC offset. For Pacific time use -08:00 during standard time and -07:00 during daylight saving time. The site displays the date, time, and timezone abbreviation using timeZone. Change timeZone if the group prefers a different display zone.
4. Add one entry under speakers for each presenter. Include a url in a speaker entry to link their name to a biography. For no abstract, use an empty string (""). Keep double quotes around text and avoid a trailing comma after the last entry.
5. Choose Commit changes, add a short description, and commit to main. GitHub Pages republishes automatically. Refresh the live page once the deployment finishes. On each page load, sessions with a start time in the future appear under Upcoming session and earlier ones appear under Past sessions. Each section runs latest to oldest.
6. To correct or cancel a listing, edit or delete its object and commit again.

GitHub Pages reference: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

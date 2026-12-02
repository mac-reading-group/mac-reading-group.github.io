# MAC Reading Group website

## Preview

Unzip the website and double-click index.html. Keep header.png in the same folder. The sign-up button opens the group's Google Form. Session times appear in Pacific and Eastern time.

## Publish with GitHub Pages

1. Create a free account at https://github.com if you need one and verify your email address.
2. Sign in and go to https://github.com/new. Name the repository mac-reading-group, select Public, enable Add README, and click Create repository.
3. In the repository's Code tab, choose Add file → Upload files. Drop index.html and header.png directly into the repository root. Choose Commit changes and commit to main.
4. Open Settings → Pages. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
5. Once deployment finishes, return to Settings → Pages and click Visit site. The usual address is https://YOUR-USERNAME.github.io/mac-reading-group/. If publication is still pending, the Actions tab shows deployment progress.
6. Open the published site, expand an abstract, check the sign-up link, and click an organizer name to verify the email recipient.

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

## Update the team, description, or sign-up form

Inside organizers, edit name, role and email. An empty email displays a plain name. Adding an address turns the name into a mail link. Only the name is shown, though the address is visible in the page source. Edit the introduction in the hero section. To change registration, replace the link on Join the reading group. Keep header.png alongside index.html when deploying.

Sessions can include end (an ISO timestamp), bios (a list of paragraphs), and resources (a list of objects with label and url). A session with an end time stays in the upcoming section until that time passes. Without an end, its start time is the cutoff. For an archived session whose time is unknown, enter date in YYYY-MM-DD format in place of start. The site shows the date with “Time unconfirmed.”

GitHub Pages reference: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

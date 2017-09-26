The Tech Talk content is stored in a data file: [/_data/techtalks.yml](/GSA/cto-website/blob/dev/_data/techtalks.yml). Any time you want to add or edit a Tech Talk, the techtalks.yml file is the place to go.

# Adding a Tech Talk

1. Edit [/_data/techtalks.yml](/GSA/cto-website/blob/dev/_data/techtalks.yml).
2. Copy and paste the entry for the previous Tech Talk to create a new entry at the top of the file.
3. Edit the new entry you just created to add details on the upcoming Tech Talk.
4. Make sure the `slides:` line is an empty value.
5. Enter the URL to the registration form on the `register:` line.

# Updating a Tech Talk

Typically, after a Tech Talk concludes, we remove the registration form link and add the slides from the Tech Talk.

1. Upload the slides in PDF format to the [Tech Talks assets folder](/GSA/cto-website/blob/dev/assets/downloads/techtalks/).
2. Edit [/_data/techtalks.yml](/GSA/cto-website/blob/dev/_data/techtalks.yml).
3. Remove the registration URL from the `register:` line.
4. Enter the URL to the slides PDF on the `slides:` line.

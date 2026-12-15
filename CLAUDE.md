# Project: Plusch\Attendance Hyderabad

## IDs
- Script ID: 18aHRou847XapPxhShqkGScboSSCRYrRYRbHpaBwzp59rWjJpZU9YyOza
- Script editor: https://script.google.com/d/18aHRou847XapPxhShqkGScboSSCRYrRYRbHpaBwzp59rWjJpZU9YyOza/edit
- Google Sheet ID: 16PrGxC4QS21exgZ5uoNj6xBy7S40Qk_3Xe-i9q8PJ3I
- Sheet URL: https://docs.google.com/spreadsheets/d/16PrGxC4QS21exgZ5uoNj6xBy7S40Qk_3Xe-i9q8PJ3I/edit
- Web app deployment ID: [not set - fill in once the web app is deployed]
- Google account: plusch (saved clasp login)

## Sheet structure
- [Tabs and key columns - fill in, or ask Claude to document them after reading the code]

## Workflow rules
- Always use `clasp --user plusch` for every clasp command in this project.
- Run `clasp --user plusch pull` before editing (the online copy may have changed).
- Commit to git before every push.
- After edits, run `clasp --user plusch push`. Never delete or rename files unless asked.
- Deploy only when asked, reusing the existing deployment so the URL stays the same:
  `clasp --user plusch deploy -i <deploymentId> -d "short note"`

## Stack notes
- Google Apps Script with HtmlService; Google Sheets as the database.

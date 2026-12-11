GROVELANDS PARKRUN VOLUNTEER REQUESTS APP

(A) Purpose

This website displays volunteer vacancies for upcoming Grovelands parkrun events and allows potential volunteers to submit a volunteering request by email.
The page reads data from a CSV roster file and only displays roles that still require volunteers.

(B) Features

- Automatically loads event dates from data/rota.csv
- Automatically calculates volunteer shortages
- Displays only roles that still need volunteers
- Hides the current event from the dropdown on event day
- Remembers the volunteer's parkrun ID on their device
- Generates a pre-populated email to the event team
- Works on mobile devices

(C) Data Files

(i) data/rota.csv

Contains:

- Timestamp in cell A1 (optional) *
- Event dates in the first row
- Volunteer roles in the first column
- Volunteer assignments in the remaining cells

* If cell A1 is empty, the website falls back to the file's Last-Modified timestamp.

(ii) data/roles.js

Contains the volunteer roles and the number of volunteers required for each role.
Example:
{ name: "Marshal", people: 4 }

(D) Updating the Roster

Current workflow:

1. Update the volunteer roster in Excel.
2. Export the roster to data/rota.csv.
3. Excel automatically commits and pushes the updated CSV to GitHub.
4. GitHub Pages updates the website.

(E) Email Workflow

When a volunteer:

1. Selects an event date
2. Selects one or more roles
3. Enters an optional parkrun ID
4. Presses CREATE EMAIL

their email application opens with a pre-populated email addressed to:
grovelands@parkrun.com

(F) Future Ideas

- Automated CSV generation from the volunteer roster webpage
- Mobile-based roster publishing workflow
- Additional volunteer statistics or reporting

# GoogleWorkspace_UserActivityReport
Google Workspace_Using the Apps Script function, I've created a script to run a report of the 100 most recent reported user events (pwd change, blocked address, etc.)

Simple Project #4

I wrote this script to bypass the need to access the Google Workspace admin dashboard. The dashboard is too big and does not lend itself to actual admin needs. This script lets me review the most recent user events to allow for quicker review and response.

Steps:

1. Create a new Sheet. Go to Extensions > Apps Scripts.
2. At the Services header, click on the "+" icon to add a service. Add the Admin SDK API service (“Admin SDK API” with the Identifier: AdminReports).
3. Enter the following in the Code.gs window:

		function fetchUserLogins() {
	  	const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
	  	sheet.clear();
	  	sheet.appendRow(['User', 'Event', 'IP', 'Date']);

	  	const reports = AdminReports.Activities.list('all', 'login', {maxResults: 50});
	  	if (reports.items) {
    		reports.items.forEach(event => {
      		const user = event.actor.email;
      		const type = event.events[0].name;
      		const ip = event.ipAddress;
      		const date = event.id.time;
      		sheet.appendRow([user, type, ip, date]);
    	});
  		}
		}
4. Save the project
5. Run manually once to authorize. Allow the requirements.
6. Open the linked Sheet to see the 100 most recent events populated.

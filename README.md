# Assignment Deadline Tracker – Smart Deadline Alert with UiPath

demonstration:
https://lnkd.in/p/dwaSnVrh

## Open and run
1. Extract the ZIP; keep Main.xaml, project.json and Assignments.xlsx together.
2. In UiPath Studio Desktop, open the extracted project via project.json.
3. On the first open, restore the two activity dependencies if Studio requests it. The project targets Windows with Visual Basic. It uses UiPath.System.Activities 24.10.8 and UiPath.Excel.Activities 2.24.4. If those versions are unavailable, select compatible installed versions in Manage Packages and validate.
4. Open Assignments.xlsx and replace the sample assignments and dates with your actual data. Keep the worksheet name Assignments and the two header labels unchanged. Format the due dates as yyyy-mm-dd. Close the workbook when finished editing.
5. Open Main.xaml and select Run File (Ctrl+F6) or Run Project. If Studio cannot resolve the relative workbook path, edit the first Assign activity to use the absolute path to Assignments.xlsx.

## Workflow
- Read Range Workbook loads the worksheet into a DataTable (no Excel application automation necessary).
- For Each Row reads Assignment Name and Due Date.
- Calculate daysDifference = (dueDate.Date - today).Days.
- If daysDifference >= 0 AndAlso daysDifference <= 3, display a message box with name, due date and days remaining.
- Expired dates and dates more than three days away are ignored. Invalid dates on named assignments are skipped and logged. Blank assignment names are ignored.
- If no assignment qualifies, show a no-upcoming-deadlines message.

The four sample alerts are for Science Report (today), Computer Lab (2 days), Physics Lab (1 day), and Geography (3 days) when run on 24 December 2026. Past Assignment (-1 day) and Later Assignment (4 days) intentionally test the boundaries. These are recreated demo dates, not recovered original records. On a later day, change the sample dates to test the same offsets.

## Offline
All data and the workflow are local. Internet may be required for initial UiPath setup, licensing/authentication and package restoration. Once the required local runtime, license and dependencies are available, this workflow itself does not use the internet. Do not delete required cached packages.
# Class Attendance App — M.Sc. CS A (Final)

## Run
1. Extract the ZIP.
2. Open the `class_attendance_app` folder in VS Code.
3. Open `index.html` with Live Server or directly in a modern browser.
4. Internet is required for the jsPDF and SheetJS CDN libraries used by PDF and Excel export.

## Features
- Supplied 41-student roster; register format `26PCS8` + two-digit D.No.
- New dates start with all students Present.
- Individual Present/Absent marking, search and filters.
- Add students by D.No, edit D.No separately, and remove students.
- D.No edits update saved attendance records while preserving statuses.
- Previous attendance dates can be opened and edited.
- Full PDF report includes complete register, separate Present Students and Absent Students sections, summary counts, and signature lines for Class Representative and Faculty In-charge.
- Excel export creates four worksheets: Summary, All Attendance, Present Students, and Absent Students.
- JSON backup export/import.
- Browser localStorage auto-save and migration from old `V26PCS...` register numbers.

## Storage note
Data is stored in this browser on this device. Export JSON backups regularly. Clearing browser data or switching devices/browsers does not transfer records automatically.

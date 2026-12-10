Magrathea Move Planner

HOW TO USE IT
Double-click index.html to open the app in any web browser—no internet connection required. At the top, a live countdown tracks the time left until moving day (Thursday, January 14, 2027 at 08:00 AM, exactly 5 weeks from today). Type a task into the input box and click "Add Task" (or press Enter) to add it to your checklist, tick checkboxes to mark tasks complete and update the progress bar percentage, or click "Delete" to remove items. Use the All / To Do / Done filters or "Clear completed" to stay organized; your tasks are saved automatically in the browser and remain there when you close and reopen the page.

WHAT I HAD TO ASK THE AI TO FIX
- Removed all external font and script links so the single index.html file works completely offline with a double-click.
- Locked the countdown to the exact target date (January 14, 2027 at 08:00 AM) instead of recalculating 5 weeks from the current time on every page reload.
- Fixed localStorage persistence so deleting every task keeps the list empty on reopen instead of repopulating the starter checklist.
- Adjusted the responsive phone layout (@media max-width: 600px) so the 4-unit countdown wraps into a 2x2 grid, the input and button stack cleanly, and long task names wrap without horizontal scrolling.
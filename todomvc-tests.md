# TodoMVC Test Cases

App tested: TodoMVC (React example) at https://todomvc.com
Browser: Firefox
Date: 8 December 2026

| ID | Test | Steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC01 | Add a task | Type "Buy milk", press Enter | Task appears in the list | Task appeared in the list | Pass |
| TC02 | Add an empty task | Press Enter with an empty box | No task is added | Nothing happened | Pass |
| TC03 | Complete a task | Click the circle next to a task | Task is marked completed | Task showed as completed | Pass |
| TC04 | Delete a task | Hover over a task, click the X | Task is removed | Task disappeared | Pass |
| TC05 | Task with only spaces | Type 3 spaces, press Enter | No task is added | Nothing happened | Pass |

## Notes
At first I thought TC02 added a blank row. After refreshing and retesting, nothing was added. The empty input box looked like a row.
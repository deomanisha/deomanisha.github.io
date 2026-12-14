# OrangeHRM Test Cases: Add Employee form

App tested: OrangeHRM open source demo (https://opensource-demo.orangehrmlive.com)
Area: PIM, Add Employee (required fields)
Browser: Firefox
Date: 14 December 2026
Note: I used fake data only and did not save any records.

| ID | Test | Steps | Expected result | Actual result | Pass/Fail |
|---|---|---|---|---|---|
| TC01 | Both names empty | Leave First and Last Name empty, click Save | "Required" messages appear, nothing saved | "Required" messages appeared, nothing saved | Pass |
| TC02 | Last Name empty | Type "Test" in First Name, leave Last Name empty, click Save | "Required" appears under Last Name | "Required" appeared under Last Name | Pass |
| TC03 | First Name empty | Leave First Name empty, type "User" in Last Name, click Save | "Required" appears under First Name | "Required" appeared under First Name | Pass |
| TC04 | Names with only spaces | Type spaces only in both names, click Save | Form is rejected | "Required" appeared under First Name and Last Name | Pass |

## Notes
At first I thought only First Name was required. Testing showed both First Name and Last Name are required.
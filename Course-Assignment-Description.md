# Course Assignment Description: Part 2

## Overview
You will have been given another team’s code for phase 1 and will need to extend it. You will
first want to examine the code base and identify any problems and fix them (e.g. was the unit
testing complete, were there any bugs, etc...) You may not simply replace the code base with
your own code. General architectural decisions must remain the same.<br><br>
The extension will be for the program to keep track of inventory (current and projected), so the
system can automatically indicate to a customer how long until their order is filled. The times in
the application should use the actual system time. The following changes are anticipated:
<br><br>
- A new Inventory class which is updated whenever an order is filled or new inventory
arrives at the warehouse. <br>
  - It should also keep track of _scheduled inventory replacements_
so an estimated date can be provided for an item on backorder. <br><br>
- A new field in the Order class, which indicates projected fill date. <br><br>
- An addition to the GUI which displays the current inventory (separate out by size and
colors), and allows the user to indicate when new Thneeds will be added to the
warehouse inventory. As new inventory arrives (when the system time reaches the
arrival date) and as orders are filled, the display should be adjusted accordingly. <br><br>
- The program should also include a feature to generate reports that indicate **how quickly**
**orders are filled**, **which items are most/least popular**, which **items get backordered**, and
**which customers order the most** product. The reports should essentially help the
business plan their inventory and marketing better in the future based on the past programmer roles<br><br>
## Roles
Each student should be the lead programmer on one of the following: Inventory and Order
classes, GUI, and reports. In addition, each student should take the lead in one of the following
roles (but teams are expected to work together to review each other’s work and make sure no
major mistakes are being made):<br><br>
- **Architect**: Work out how the classes and GUI will work together for the final program.
What methods will each class need? What data will each class need? Etc...<br><br>
- **Tester**: Create unit tests for each class, and an overall test for the project. Make sure to
test for boundary cases and malformed input. <br><br>
- **Document/Repo**: Ensure all code is documented and committed properly, including test
code.

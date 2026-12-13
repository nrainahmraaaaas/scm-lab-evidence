\# Session 2 Reflection



\### Q1. How do Issues and pull requests together support change control?



Issues record the reason for a change and define its expected result and acceptance criteria. Pull requests propose the actual changes and provide a place for reviewing and discussing them. Together, they make changes traceable from the initial request until the change is merged into the main branch.



\### Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because Branch A and Branch B started from the same commit but changed the same line in `conflict-demo.md` differently. Git could not automatically decide which version to keep. A team can reduce conflicts by communicating regularly, coordinating file changes, and merging changes frequently.



\### Q3. What would be lost if people merged straight into main without a pull request?



Without pull requests, changes would not have a proper review and discussion process before being merged. Potential mistakes or issues might go unnoticed. The team would also lose useful review comments and a clear record of why and how changes were made.


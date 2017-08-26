## Actors Involved
1. Engg manager (EM)
2. Team Member
3. Product Manager (PM)
4. Curious Lady

## High Level Stories

### Team Setup Related Stories
1. An EM should be able to create/modify/delete his team (P1)
2. An EM should be able to add team members to the team. (P0)
3. An EM should be able to specify the productivity factor, skill level for each team member (P0)
3. Any team member deletion should replan the quarterly plan for the team. (P2)
4. Ability to support multiple teams/EM (P0)

### Quarterly Planning Related Stories
1. An EM can initiate a new quarter which will do the following things: (P0)
* initiate calendar for the current quarter
* Populate on-call on rotation basis for all team members
* Send out leave plan requests to all team members asking them to update leaves.
2. An EM can request available free bandwidth for a quarter. (P0)
3. An EM can view the plan for the day/week/2 weeks/quarter (P0)
4. An EM can input the list of OKRs. Each OKR should have a ID, Name, Description, jiraEpic, effortinPersonDays, complexity, priority, parallelism, dependentOKR. (P0)
5. On entering the list of OKRs for a quarter the quarterly planning will be done automatically. (P0)

### Quarterly execution related stories
1. Each team member should be able to view OKRs he will be working on at a day/week/2 week/ quarter level. (P0)
2. Each team member should be able to enter his leave schedule and the quarterly plan should automatically readjust to the new available bandwidth.(P0)
3. Each team member can request on-call schedule swapping for their on-call. The request will be accepted / rejected based on feasibility. (P1)
4. A PM should be able to view the current status of all OKRs for that quarter. This view should have estimated completion date, % effort remaining. (P0)
5. An EM should be able to pause execution/drop an OKR and Readjust the plan for the remaining quarter. (P2)
6. The entire quarter once planned should be open for manual updates/adjustments. (P0)
7. The curious lady should have a view of the current OKR status/completion dates for a quarter.
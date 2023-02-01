**What is RFW?**
* RFW stands for request for work. 
* It is a detailed product specification, which the Product Department submits following a standard template. 
* It should be filled by all the stakeholders by holding a meeting. 
* It should focus on what should be made by the developers and why they should make it.

**What is RFC?**
* RFC stands for request for comments. 
* It is a detailed engineering specification, which R&D Department submits following a standard template, based on the underlying RFW. 
* It should focus more on how specifications will be satisfied and when.
* It should be sealed within three days after getting aprroval from NT, Mikko and Elie.
* Once it is sealed, it can't be change as changing it would be playing on a football ground with shifting goal post.
* During RFC review period, developer can reach out to their fellow developers to get opinions.
* It should not last more than two weeks.
* The work items in an RFC should be:
   * creating value
   * having estimation of less than one day
   * testable
   * converted to issue and linked to a PR so that peer developer can review and merge the code to main code.
   * in project kanban board to track the work items

**How should you start developing?**

Once the RFC is ready, 

- Create new repo using our [openpecha-project-template](https://github.com/OpenPecha/openpecha-project-template/generate).
- Make a kanban board in the project repo(name should be same as repo name)
- Transfer the RFC(issue in Requests repo) to new project repo
- Convert all the work items into issues
- Add all the issues to kanban board
- Clone the repo to local
- Make a feature branch
- Checkout to that branch
- start working on it
- once tested send PR to main
- Make next feature branch for the next work item and continue till you have exhausted the items

**Daily standup meeting**
* Daily standup meetings will be happening from 4-5pm
* During daily standup meeting, developers are suppose to answer three questions. Those are:
   * What have you done today?
   * What are you going to do tomorrow?
   * What kind of unexpected issues are you facing that is stopping you from complete you work items?
* Meeting will be finishing within ten minutes and each developer will be getting five minutes to answer.
* Sprint master will be joining the meeting to make sure meetings are happening everyday and on time.
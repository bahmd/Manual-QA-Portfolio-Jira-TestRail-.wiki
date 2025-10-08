In this section, I will demonstrate the process for analysis and test case creation in 2 cases: when there is an application with no test cases or documentation available, and another scenario where we have a user story with well-defined acceptance criteria and expected results and outcomes.

Demo site used: https://practicesoftwaretesting.com/ - Further documentation can be found [here](https://github.com/testsmith-io/practice-software-testing?tab=readme-ov-file)
<br><br>
Considering it's an existing application with no test cases, my initial approach is to study all existing documentation (when available) and perform a brief exploratory test to get familiarized with the features and functionalities. If there is no documentation available, I first do some exploratory testing and then reach out to product owners to get a better understangind of specific product rules.<br>
In this case, we have a website for a tool shop e-commerce<br>
If it were the analysis of a new user story, I would go through the work item, analyse each acceptance criteria, check whether there are test cases that touch the affected areas or not and work from there. If there are any test cases, I would update them and add new if needed. If there are no test cases, I would just create new ones as needed.

# Test Scenario creation
I came up with the scenarios that I would like to have covered for the website
I have listed all those scenarios in TestRail, and divided them in 3 sections (General navigation, Regular users test cases, and Admin users test cases)
[![Alt Text](https://github.com/user-attachments/assets/22d37266-4f92-43b6-86ae-3f221538c467)](https://github.com/user-attachments/assets/22d37266-4f92-43b6-86ae-3f221538c467)

>Here is the complete list of test scenarios:
[ToolshopDemo-TestCases.xlsx](https://github.com/user-attachments/files/22649372/ToolshopDemo-TestCases.xlsx)


_This list can have new test cases added as I progress during my test case creation process. I might come up with new scenarios._

# Test Case Creation
It's time to start documenting and adding details to the test cases from the previous step.
Besides creating Sections to make categorization easier, I make use of Labels and Shared Steps when convenient. 
Creating labels adds another layer of filtering test cases, while shared steps allow me to reuse frequent steps without the need to rewrite them every time I need to. Also, if there's a change in one shared step, I don't need to update all test cases where it is used: I only update the affected step, and the changes are reflected to all test cases. <br>
[Here is an example of a Shared Step](https://github.com/user-attachments/assets/cf2f4f1d-efd9-44cd-81c8-3d567dc7f419)

Below are 3 examples I detailed from the Toolshop website:


This first test case I created in a scenario of coming up with regression test cases (when there isn't a related user story under development and the work already exists in the application but has never been documented in a test case)
**Test Case C1 - Sorting products**
[![Alt Text](https://github.com/user-attachments/assets/0bec8e12-2307-4e99-9886-4d4dfb0a00f1)](https://github.com/user-attachments/assets/0bec8e12-2307-4e99-9886-4d4dfb0a00f1)
<br><br>
The following two test cases were created imagining a scenario of a new upcoming work, where a user story was created in Jira, and the work was done taking into account the details in the user story. It is possible to see that those test cases have a Jira item as a reference in TestRail
**Test Case C35 - Negative testing of the Sign in form**
[![Alt Text](https://github.com/user-attachments/assets/7c8ffced-bba2-4cf7-baa2-cc1d9b1cf23a)](https://github.com/user-attachments/assets/7c8ffced-bba2-4cf7-baa2-cc1d9b1cf23a)
<br><br>
**Test Case C9 - Sign in with a regular (non-admin) user**
[![Alt Text](https://github.com/user-attachments/assets/0ae9d89d-884d-4464-b0df-3232e1e3f1b0)](https://github.com/user-attachments/assets/0ae9d89d-884d-4464-b0df-3232e1e3f1b0)
<br><br>
Similarly, it is possible to see, in Jira, all the related test cases are listed under the ticket's information
[![Alt Text](https://github.com/user-attachments/assets/039c8776-148e-4136-b773-3a89a10400e1)](https://github.com/user-attachments/assets/039c8776-148e-4136-b773-3a89a10400e1)
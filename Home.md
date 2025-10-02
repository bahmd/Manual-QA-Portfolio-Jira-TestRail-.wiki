Here I am going to demonstrate how I use TestRail and other similar tools for test case creation, documentation, and execution.

Demo site used: https://practicesoftwaretesting.com/

## Analysis:
My initial approach is to study all existing documentation and perform a brief exploratory test to get familiarized with the features and functionalities.
In this case, we have a website for a tool shop e-commerce

## Test Scenario creation
I came up with the scenarios that I would like to have covered for the website
I have listed all those scenarios in TestRail, and divided them in 3 sections (General navigation, Regular users test cases, and Admin users test cases)
[![Alt Text](https://github.com/user-attachments/assets/22d37266-4f92-43b6-86ae-3f221538c467)](https://github.com/user-attachments/assets/22d37266-4f92-43b6-86ae-3f221538c467)

>Here is the complete list of test scenarios:
[ToolshopDemo-TestCases.xlsx](https://github.com/user-attachments/files/22649372/ToolshopDemo-TestCases.xlsx)


_This list can have new test cases added as I progress during my test case creation process. I might come up with new scenarios._

## Test Case Creation
It's time to start documenting and adding details to the test cases from the previous step.
Besides creating Sections to make categorization easier, I make use of Labels and Shared Steps when convenient. 
Creating labels adds another layer of filtering test cases, while shared steps allow me to reuse frequent steps without the need to rewrite them every time I need to. Also, if there's a change in one shared step, I don't need to update all test cases where it is used: I only update the affected step, and the changes are reflected to all test cases. [An example of a Shared Step](https://github.com/user-attachments/assets/cf2f4f1d-efd9-44cd-81c8-3d567dc7f419)

Below are 3 examples detailed from the Toolshop website:


**Test Case C1 - Sorting products**
[![Alt Text](https://github.com/user-attachments/assets/0bec8e12-2307-4e99-9886-4d4dfb0a00f1)](https://github.com/user-attachments/assets/0bec8e12-2307-4e99-9886-4d4dfb0a00f1)
<br /><br />
**Test Case C35 - Negative testing of the Sign in form (with reference to an existing Jira user story)**
[![Alt Text](https://github.com/user-attachments/assets/7c8ffced-bba2-4cf7-baa2-cc1d9b1cf23a)](https://github.com/user-attachments/assets/7c8ffced-bba2-4cf7-baa2-cc1d9b1cf23a)
<br /><br />
**Test Case C9 - Sign in with a regular (non-admin) user (with reference to an existing Jira user story)**
[![Alt Text](https://github.com/user-attachments/assets/0ae9d89d-884d-4464-b0df-3232e1e3f1b0)](https://github.com/user-attachments/assets/0ae9d89d-884d-4464-b0df-3232e1e3f1b0)
<br /><br />
It is possible to see, in Jira, all the related test cases
[![Alt Text](https://github.com/user-attachments/assets/039c8776-148e-4136-b773-3a89a10400e1)](https://github.com/user-attachments/assets/039c8776-148e-4136-b773-3a89a10400e1)


## Begin Test Run
I usually work by creating a Test Run for a specific user story (containing only the test cases related to that story) or by creating other purpose test runs aligned with the objectives aimed at. Other examples of test runs are: smoke test, and regression test, where I select test cases regardless of their related user stories, but aligned to the test run objectives. <br />
Below is an example of the Test Run created for a user story in the ToolShip Demo project. The user story is about the user login page and the sign in functionality.
[![Alt Text](https://github.com/user-attachments/assets/726914d1-7838-4d44-b2c2-8d8ed82ea29f)](https://github.com/user-attachments/assets/726914d1-7838-4d44-b2c2-8d8ed82ea29f)

### Running a Test Case
asd

### Finding a Defect
asd 

## Bug Report
asd
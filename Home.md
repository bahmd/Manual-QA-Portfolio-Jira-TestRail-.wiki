Here, I am going to demonstrate how I use TestRail and other similar tools for test case creation, documentation, and execution, and for bug report.<br>
I setup a demo account in Jira and in TestRail, linked both, created a sprint for the demo testing project, and will showcase all the processes I use while working 

Demo site used: https://practicesoftwaretesting.com/ - Further documentation can be found [here](https://github.com/testsmith-io/practice-software-testing?tab=readme-ov-file)

## Analysis:
Considering it's an existing application with no test cases, my initial approach is to study all existing documentation and perform a brief exploratory test to get familiarized with the features and functionalities.<br>
In this case, we have a website for a tool shop e-commerce<br>
If it were the analysis of a new user story, I would go through the work item, analyse each acceptance criteria, check whether there are test cases that touch the affected areas or not and work from there. If there are any test cases, I would update them and add new if needed. If there are no test cases, I would just create new ones as needed.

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


## Begin Test Run
I usually work by creating a Test Run for a specific user story (containing only the test cases related to that story) or by creating other purpose test runs aligned with the objectives aimed at. Other examples of test runs are: smoke test, and regression test, where I select test cases regardless of their related user stories, but aligned to the test run objectives. <br>
Below is an example of the Test Run created for a user story in the ToolShip Demo project. The user story is about the user login page and the sign in functionality. Only the test cases linked to the desired user story are considered.
[![Alt Text](https://github.com/user-attachments/assets/726914d1-7838-4d44-b2c2-8d8ed82ea29f)](https://github.com/user-attachments/assets/726914d1-7838-4d44-b2c2-8d8ed82ea29f)

### Running a Test Case
I go through each step, adding all relevant information and evidence.
[![Alt Text](https://github.com/user-attachments/assets/d73b8639-af73-4bfb-bb1a-834923c997c0)](https://github.com/user-attachments/assets/d73b8639-af73-4bfb-bb1a-834923c997c0)


### Finding a Defect
If, while executing the test cases, I notice any unexpected behavior or a mismatch in the design, I take the following actions:<br>
* **If it's a functional issue**
1. I try to reproduce it again to get a first understanding of the issue
2. I take note of as much information as possible that could interfere with the issue happening (browser, browser version, OS, user credentials, user permissions, connection type, device, etc)
3. I try to reproduce the same issue with different variables (another user, other browser, other device type, etc.)
4. I try to reproduce it in Production to determine if it's a new or an existing issue
5. I collect logs, screenshots, and, when possible, record videos of the issue happening to add to the bug report<br>
_All of this is based on acceptance criteria if it's a new user story, or existing product documentation_
<br><br>
* **If it's a cosmetic issue**
1. I access product design documentation (usually Figma) to compare my findings
2. I take a screenshot of the screen
3. I make annotations on my screenshot with the comparisons (expected x actual)

## Bug Report
For creating the bugs, I will use another version of the application, which has defects added to it. This version of the demo site can be accessed [here](https://with-bugs.practicesoftwaretesting.com/)<br>
### Functional issue
The following test case failed with a defect on the marked step. Hence, I created a defect in Jira and linked it to the test case run
[![Alt Text](https://github.com/user-attachments/assets/f02cdf0f-d463-404d-a6ad-e4751f0c469e)](https://github.com/user-attachments/assets/f02cdf0f-d463-404d-a6ad-e4751f0c469e)

A complete list of all defects associated to the test case can be seen in the Defects tab
[![Alt Text](https://github.com/user-attachments/assets/76264ad0-07b0-4323-9e3b-5c5aa98e131b)](https://github.com/user-attachments/assets/76264ad0-07b0-4323-9e3b-5c5aa98e131b)
<br><br>
The image below shows the defect created in Jira
[![Alt Text](https://github.com/user-attachments/assets/f6bd66a9-5b17-4693-b953-dda25a547a56)](https://github.com/user-attachments/assets/f6bd66a9-5b17-4693-b953-dda25a547a56)
<br><br>
The detailed screenshots can be found [here](https://github.com/user-attachments/assets/9084cc48-f8c8-4ac1-97a0-96063cedc632), and [here](https://github.com/user-attachments/assets/2a4dbfbc-8410-4b5c-8413-0f2444a08a28). <br>
The video can be seen [here](https://github.com/user-attachments/assets/53012297-d190-4c2d-9905-4de18f59afb4)
<br><br>
### Cosmetic issue
[![Alt Text](https://github.com/user-attachments/assets/cab896e2-b267-46de-86a6-cb28c0cb3a38)](https://github.com/user-attachments/assets/cab896e2-b267-46de-86a6-cb28c0cb3a38)
<br>
The screenshot for the Expected form can be seen [here](https://github.com/user-attachments/assets/028f264a-a5ee-4d04-826a-13a10b650f2b).<br>
The screenshot for the Actual form can be seen [here](https://github.com/user-attachments/assets/7c0aa3b7-032b-43c6-aef1-6a23c95e78bd).

***

#### Reference: Severity X Priority
**Severity**<br>
> The severity of an issue is referred to as its impact, including how it affects the application's functionality. <br>
> Severity can be divided into the following 4 types: <br>
> * **Critical:** An issue that fully prevents the testing of a feature or product <br>
> * **Major:** Any feature of significant importance that doesn't meet the client's needs and deviates from the expected behavior<br>
> * **Minor:** When a product or application fails to meet certain criteria or has an unusual behavior, but it does not affect the overall functionality<br>
> * **Low:** Issues that don't affect the usability of the product, for example: alignment, spelling, fonts, etc.


**Priority**<br>
> The order in which we address a defect is determined by its priority, and is determined according to the curtomer's needs. The higher the priority, the faster the issue should be addressed.<br>
> Priority can be divided into the following types:<br>
> * **High:** If the impact on the application is significant<br>
> * **Medium:** If the current version in development must have the fix before the release happens <br>
> * **Low:** It is an issue that can be addressed after other more urgent issues have been resolved.


The graph below explains how the decision between severity and priority is made:<br>
[![Alt Text](https://github.com/user-attachments/assets/4b6be5fd-1489-4bf2-ba44-104647f5d142)](https://github.com/user-attachments/assets/4b6be5fd-1489-4bf2-ba44-104647f5d142)
<br>
[Source](https://spincareer.com/examples-for-high-severity-priority-and-low-severity-priority-defects-in-your-current-project/)
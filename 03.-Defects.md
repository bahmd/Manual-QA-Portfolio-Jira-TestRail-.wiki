# Finding a Defect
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

# Bug Report
For creating the bugs, I will use another version of the application, which has defects added to it. This version of the demo site can be accessed [here](https://with-bugs.practicesoftwaretesting.com/)<br>
## Functional issue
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
## Cosmetic issue
[![Alt Text](https://github.com/user-attachments/assets/cab896e2-b267-46de-86a6-cb28c0cb3a38)](https://github.com/user-attachments/assets/cab896e2-b267-46de-86a6-cb28c0cb3a38)
<br>
The screenshot for the Expected form can be seen [here](https://github.com/user-attachments/assets/028f264a-a5ee-4d04-826a-13a10b650f2b).<br>
The screenshot for the Actual form can be seen [here](https://github.com/user-attachments/assets/7c0aa3b7-032b-43c6-aef1-6a23c95e78bd).


***

The image below represents a common life cycle of a bug

[![Alt Text](https://github.com/user-attachments/assets/e4a9091e-e194-4d6c-b77d-13d98a0cb491)](https://github.com/user-attachments/assets/e4a9091e-e194-4d6c-b77d-13d98a0cb491)

***

## Reference: Severity X Priority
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
[![Alt Text](https://github.com/user-attachments/assets/a0dd410f-8408-45a8-afa7-2f3be8ad917e)](https://github.com/user-attachments/assets/a0dd410f-8408-45a8-afa7-2f3be8ad917e)
<br>
[Source](https://spincareer.com/examples-for-high-severity-priority-and-low-severity-priority-defects-in-your-current-project/)
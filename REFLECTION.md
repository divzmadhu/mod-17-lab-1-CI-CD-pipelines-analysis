# Module 17 - Deploying MERN Applications
# Lab 1: CI/CD Pipelines Analysis

## Introduction

This lab focuses on understanding the importance of Continuous Integration and Continuous Deployment (CI/CD) in modern software development. It explores how CI/CD pipelines help automate repetitive development tasks, reduce human errors, and make the software delivery process more reliable and efficient. Through the assigned article and videos, I explored the differences between Continuous Integration and Continuous Deployment, compared popular CI/CD tools such as GitHub Actions, GitLab CI, and Jenkins, and learned how automation can improve development workflows. I also related these concepts to my previous experiences working with React, Express, MongoDB, API development, authentication, and application deployment.

## 1. The Business Value of CI/CD

The most important business reason for adopting a CI/CD pipeline is to deliver reliable software more efficiently while reducing the time and effort spent on repetitive manual tasks. In a manual development process, developers have to perform several steps to build, test, and deploy an application. This not only slows down the release process but also increases the possibility of human errors. By automating these activities, a CI/CD pipeline helps teams identify problems earlier, maintain software quality, and deliver updates more consistently. It also allows developers to spend more time improving features rather than repeatedly performing deployment-related tasks.

From my experience working on projects such as the Product API and Secure Web Portal, I understand how much manual effort goes into testing application functionality after making code changes. For example, after modifying an API route, I would manually use Postman to verify that the endpoint returned the expected response. An automated pipeline could run predefined tests whenever code is pushed to GitHub, helping identify issues before they reach production. This would make the development process more efficient and reduce the risk of introducing errors into an application used by customers.

## 2. Continuous Integration vs. Continuous Deployment

Continuous Integration (CI) and Continuous Deployment (CD) are two related stages of an automated software development workflow, but they serve different purposes.

Continuous Integration focuses on regularly integrating code changes into a shared repository. Whenever developers push their changes, automated processes can build the application and run tests to identify errors or problems. This helps developers detect issues early rather than discovering them later during deployment.

Continuous Deployment takes the process further by automatically releasing code changes to the production environment after they successfully pass the required build and testing stages. This reduces the need for developers to manually deploy every update and helps make new features and bug fixes available to users more quickly.

The transition from Continuous Integration to Continuous Deployment happens after the code has successfully passed the required validation checks. CI ensures that the changes are properly integrated and tested, while CD takes the validated changes and deploys them to production.

For example, in my REST Countries React project, I used GitHub to manage my source code and Vercel to deploy the application. If a CI/CD pipeline were configured, pushing a new change to GitHub could trigger an automated build and testing process. Once the checks passed, the updated application could be deployed automatically. This would reduce manual effort and help ensure that only changes that pass the required checks are released.

## 3. CI/CD Tool Comparison

For a small, budget-conscious startup that already uses GitHub for source code management, I would recommend GitHub Actions. One important reason is its direct integration with GitHub repositories. According to the article, setting up GitHub Actions is relatively simple because developers only need to add a workflow file inside the `.github/workflows` directory. This allows the team to automate builds, tests, and deployments without introducing another platform or significantly changing its existing development workflow.

Another reason is its cost-effectiveness. The article states that GitHub Actions offers 2,000 free Linux minutes per month, compared to GitLab CI's 400 free minutes. Although Jenkins is free to use, maintaining its servers, plugins, and infrastructure can introduce additional costs. For a startup trying to manage its expenses, GitHub Actions provides a practical option as long as its usage remains within the free allowance.

The article also highlights the extensive GitHub Actions Marketplace, which provides access to thousands of reusable actions and third-party integrations. This can save development time because the team does not have to create every automation task from scratch.

Based on my experience managing projects through GitHub, including my React application and Express API projects, I can relate to the convenience of keeping development activities within the same platform. GitHub Actions would allow me to automate repetitive tasks directly within these repositories. Overall, I believe it offers a suitable balance of simplicity, integration, and affordability for a small startup.

## 4. Flexibility vs. Simplicity

Jenkins would be a significant advantage over GitHub Actions in an organization that manages multiple applications with complex and specialized deployment requirements. For example, consider a large organization that maintains older applications running on internal servers alongside newer applications hosted in cloud environments. These applications may require different build processes, testing tools, deployment configurations, and security requirements. In such a situation, the organization may need a highly customizable automation system to coordinate these different workflows.

According to the article, Jenkins provides extensive customization and supports a large plugin ecosystem with more than 3,000 plugins. This allows development teams to integrate different tools and create automation workflows that meet their specific requirements. Although Jenkins requires additional effort to configure, maintain its plugins, and manage its infrastructure, its flexibility can be worth the investment when standard automation workflows are not sufficient.

In comparison, GitHub Actions would be a more straightforward choice for projects with conventional development and deployment requirements. For example, my previous React and Express projects could benefit from GitHub Actions because their build and testing processes are relatively straightforward. However, for an organization managing complex legacy systems and specialized infrastructure, I believe Jenkins' customization and control could provide greater value despite its higher maintenance requirements.

## 5. Personal Connection

One example from my previous projects where CI/CD could have been useful is my Module 14 Secure Web Portal project. During development, I implemented user authentication and bookmark management features, including ownership protection to ensure that users could only access and modify their own bookmarks. I manually tested these functionalities using Postman with different user accounts and authentication tokens to verify that unauthorized access was prevented.

For example, after creating a bookmark using one user's account, I tested whether another user could access or modify that bookmark. I had to perform these checks manually and examine the API responses to confirm that the ownership restrictions were working correctly.

A CI/CD pipeline could automate these repetitive testing activities by running predefined tests whenever changes are pushed to GitHub. If a modification to the authentication middleware or bookmark routes accidentally affected ownership protection, the automated tests could identify the problem before the changes reached production. This would reduce manual testing effort, help prevent existing functionality from breaking, and improve the reliability of the application. Through this example, I can see how CI/CD automation could make the development process more efficient while helping maintain application security and quality.

## Conclusion

Through this lab, I gained a better understanding of how CI/CD pipelines improve the software development and delivery process by automating repetitive tasks such as building, testing, and deploying applications. I learned that Continuous Integration helps identify problems early by validating code changes, while Continuous Deployment takes the process further by automatically releasing successfully tested changes to production. Comparing GitHub Actions, GitLab CI, and Jenkins also helped me understand that choosing a CI/CD tool depends on the team's existing development environment, budget, and customization requirements. For smaller projects that already use GitHub, GitHub Actions provides a convenient starting point for automation, while Jenkins may be more suitable for organizations with complex requirements. Reflecting on my previous projects, I can see how automating repetitive testing activities could reduce manual effort, prevent errors, and improve application reliability. I hope to apply these concepts in my future development projects.

## References

1. Alex Aslam. *GitHub Actions vs. GitLab CI vs. Jenkins: Which CI/CD Tool Fits Your Stack?* DEV Community, May 14, 2025.

2. *DevOps CI/CD Explained in 100 Seconds.* YouTube.

3. *CI/CD Tutorial using GitHub Actions.* YouTube.

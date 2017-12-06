## What is GitFlow?

According to Brandom Morelli on his Medium article, &quot;Trunk-based Development vs. Git Flow&quot;, Git flow is where you have one main development branch with strict access to it, often called the **develop** branch.

Developers create feature branches from this main branch and work on them. Once they are done, they create pull requests. In pull requests, other developers comment on changes and may have discussions. Once an agreement has been made, the feature branch will be merged with the main branch.

## Why GitFlow?

GitFlow is a great development workflow when working with a group of mostly junior developers. As everyone in Murgaloids do not have senior level software development level skills in the industry, it is best to closely monitor the work that is being produced. GitFlow also allows developers to learn from one another and help them improve on their skills faster.

## How Murgaloids are Using GitFlow

We are going to utilized GitFlow the way it is intended to be used. Here are some guidelines that should be followed:

- Every commit should be **production ready**
- Pull requests should only be accepted once the majority of the team members agree that it should be accepted
- Each use case should be produced in its own separate branch to separate concerns
- If a pull request receives comments/concerns about the quality of the code and the majority of the team members agree with those concerns, the requester should make those changes and get the &quot;okays&quot; from the majority of the team members before pushing to the master branch
## What is Git Flow?

According to [Brandom Morelli](https://codeburst.io/@bmorelli25) on his Medium article, [&quot;Trunk-based Development vs. Git Flow&quot;](https://codeburst.io/trunk-based-development-vs-git-flow-a0212a6cae64), Git flow is where you have one main development branch with strict access to it, often called the **development** branch.

Developers create **feature** branches from this main branch and work on them. Once they are done, they create pull requests. In pull requests, other developers comment on changes and may have discussions. Once an agreement has been made, the feature branch will be merged with the main branch.

## Why Git Flow?

Git Flow is a great development workflow when working with a group of mostly junior developers. As everyone in Murgaloids do not have senior level software development skills in the industry, it is best to closely monitor the work that is being produced. Git Flow also allows developers to learn from one another and help them improve on their skills faster.

## How Murgaloids are Using Git Flow

We are going to utilized Git Flow the way it is intended to be used. Here are some guidelines that should be followed:

- Every commit should be **production ready**
- Each use case should be produced in its own separate branch to separate concerns
- Each use case should have [unit tests](http://searchsoftwarequality.techtarget.com/definition/unit-testing) to prove that the relatively small piece of code is doing what it is intended to do
- Pull requests should only be accepted once the majority of the team members agree that it should be accepted
- If a pull request receives comments/concerns about the quality of the code and the majority of the team members agree with those concerns, the requester should make those changes and get the &quot;okays&quot; from the majority of the team members before merging with the master branch
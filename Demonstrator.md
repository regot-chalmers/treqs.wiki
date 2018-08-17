We are at the moment tasked with demonstrating TReqs to a number of interested stakeholders, including companies and academic events (such as the IEEE RE conference 2018). This page is a living document to guide such demonstrations it is based on our initial proposal of a tool demo for RE'18.

## Introduction
This document is the appendix for the extended abstract of the T-Reqs tool demo submitted to RE 2018. 

## Presentation
We intend to present this tool demo in multiple ways. 

### Pitch based on Power Point
We will prepare a short presentation with motivation and challenges, as well as a summary of our findings as discussed in the extended abstract.
This presentation could be given in a classic session together with the demonstration described below or as a pitch in a poster session.

### Poster
A small poster would highlight the key idea and provide a QR code and conventional link to a demonstrator. 

## Demonstration
We would demonstrate T-Reqs based on an online demonstrator.
If our proposal is accepted, we will create an artificial example with a small number of artificial, but realistic requirements on an open platform (most likely github). 
We would share this link for conference attendees to explore, but also use it during a life demo. 

### Life demo
We intend to base our life demo based on the six user stories presented in the extended abstract. 

#### T-Reqs structure
We will show how requirements are represented in markdown, which meta data we typically store and how a requirements document is stored in relation to other software artefacts.

#### User stories
For each user story, we demonstrate the key concerns of the main actor and the general context in which the interaction with T-Reqs would take place. In addition, we provide manual test cases that offer a step by step guide on how to demonstrate that a user story can be fulfilled through T-Reqs. This allows flexible demonstration, e.g. for a given audience, we can pick the user story most interesting to them and then move step by step through the test. Without any preference from the audience, the following order gives a good overview:

1. Show user stories on [github issues](https://github.com/regot-chalmers/treqs/issues?q=is%3Aissue+is%3Aopen+label%3A%22user+story%22)  or on [git](https://github.com/regot-chalmers/treqs/blob/master/requirements/US_all.md)
1. Then go to [manual tests](https://github.com/regot-chalmers/treqs/blob/master/tests/TC_manual.md) 

Few things to do during a life demo:
- Discover that US1 does no longer exist through treqs and remove it
- Add user story US5 on github and then write requirements for it

Note: In the future, we want user stories only in the issue tracker, currently, they are also stored in the repository.
 
For example:

>**US1** As a member of a XFT, I want to
>- **a)** ... share new knowledge we learnt about existing requirements during a sprint so that our implementation and the requirements on system level are consistent.
>- **b)** ... be aware of requirements changes that affect my team so that we can pro-actively address dependencies.

Assume a XFT working on a significant new feature during a sprint. 
For their work, they have created a team branch (we would show such a team branch in git/github). 
While exploring the details of the feature, the team has acquired new knowledge about underlying requirements and what is valued by the customer. 
The feature demo to customer representatives was successful, as well as the system integration and performance tests. 
All is ready to push to the main branch, thus triggering the process to include the changed feature in the next monthly release. 

Before doing that, the team reviews the changes to the system requirements in T-Reqs. 
They adjust some requirements. 

Then, they attempt to push to the main branch. 
However, git does not allow the push, since some of the files have changed both on the team and on the main branch. 
The team pulls the changes from the main branch and is notified about conflicts. 
Most of them can be auto merged, but one conflict in a requirements file requires manual work. 

We will demonstrate how the conflicting requirement can be located and how git can be used to understand the conflicting change.

The team discusses the conflicting change and decides to contact the team that updated the requirement in parallel. 
Since the requirement now becomes a bit more complex, they decide to rely on gerrit for a review.
They stage the changes accordingly and invite key stakeholders for a review. 

We will demonstrate how knowledge is shared in both directions. 

## Concluding remark

It is our belief that such an interactive demo would be most valuable and we prefer it over a video demonstration (which we will provide on request).
Since T-Reqs is in industrial use, we hope to build a community around this solution.
Sharing a demo publicly on github is a first step into this direction.

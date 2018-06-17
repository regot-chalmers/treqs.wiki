TReqs relies heavily on git and gerrit for managing system requirements in large-scale agile projects. In addition to these tools, it consists of the following:
- Conventions
- Templates
- Scripts

This repository manages TReqs own requirements in accordance to the TReqs vision. Thus, in addition to updating the items above, also the following items can be further developed in this project:
- _Customer value_ (or: user requirements) of TReqs, describing what value TReqs is to provide to its stakeholders. As a convention, we use user stories to express these.
- _System requirements_ of TReqs, describing how TReqs is providing customer value. As a convention, we use _TReqs-shall-_statements for these.
- _Tests_ related to system requirements (and to the scripts above).

## How to contribute
1. Sign in to gerrithub
1. You can log in at gerrithub and authorize your github account.
1. Clone TReqs via gerrithub

`git clone ssh://USERNAME@review.gerrithub.io:29418/regot-chalmers/treqs`

3. Make any changes
1. Finally push to

`git push ssh://USERNAME@review.gerrithub.io:29418/regot-chalmers/treqs HEAD:refs/for/master`

Since TReqs is a new project and does not yet have a lot of external commits, it might be a good idea to check out your change on gerrithub and assign somebody from the core team to review your proposed change.

Once your change is positively reviewed, gerrit will automatically merge it to github.
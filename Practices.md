## Team agile practices
- daily time is 13:00
- daily space (on-site: A146 & remote in [slack](https://app.slack.com/client/T1ENCAF0F/CSDV9CA31) if any member is away)
- weekly time is on Wednesdays at 12:00
- Sprint duration (3 weeks)
- other ceremonies (demo/retro/planning)
- QA (testing)
 
## Team development & testing practices
- [DoD](https://github.com/Aalto-LeTech/intellij-plugin/wiki/Definition-of-Done)
- automated style checking
- testing: unit testing, integrated manual testing
- PR reviews
- branching (no straight pushes to master), issue = branch
- commit messages and **issue referencing** 
- deployment:
  - test branch - is where the feature branches are getting merged into - deploys to the "test" plugin repo
  - master branch = test branch + all three OS level manual testing & bugs - deploys to the JB plugin repo ("stable")
- commenting the code

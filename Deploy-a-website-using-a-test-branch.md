### Outline

1. Identify the test branch
2. Update your dev branch
3. Create a test branch in your repository (if necessary)
4. Update your test branch
5. Deploy to Azure or Heroku
6. Website setup examples

### Identify the test branch

Choosing a test branch is easy.  Use the list below to help you understand how the repository is organized.

* dev - The dev branch will eventually feed the next release to master.  It is in constant development and changes often.  Not everything in dev makes it into master.  Deploy dev to test new features or bug fixes before they're pushed to a release branch.
* release/name - Release branches freeze a snapshot of the dev branch.  Releases are used for final testing before pushing to master.  At this stage, the focus is squashing last minute bugs.  Deploy the latest release branch to assist with final testing.  
* wip/name - The wip branches are snapshots of the dev branch.  They are used to develop a new feature or bug fix independently.  After initial development and testing, the code may be merged into dev.  Deploy one of these branches if you're interested in testing a specific new feature or bug fix during its development.

### Update your copy of dev

Development occurs constantly.  The first thing you should do is update your copy of dev.  

1. Login to GitHub, then 

### Create the test branch

Your fork of cgm-remote-monitor probably contains a dev branch, and likely several others that are still under development.  Sometimes your fork will not have the branch you wish to test.  If not, you must first create the branch.

1. Login to GitHub, then go to your cgm-remote-monitor repository.
2. Switch to the dev branch

### Outline

1. Identify the test branch of code to deploy
2. Update your copy of dev
3. Create a test branch of the same name in your fork (if necessary)
4. Update your branch using the Update Fork tool
5. Deploy to Azure or Heroku
6. Website setup examples

### Identify the test branch

Choosing a test branch is easy once you know how the repository is organized.  Use the list below to help you determine what to try.

* dev - The code in the dev branch will eventually feed the next release.  It is in a constant state of development and changes often.  Not everything in dev makes it into master.  Deploy this branch to test new features or bug fixes after initial development and before they're published to master.
* release/name - Release branches freeze a snapshot of the dev branch for final testing before pushing to master for public use.  At this stage, squashing any last minute bugs is the focus.  Deploy the latest release branch to assist with final testing before public release.  
* wip/name - The wip branches are snapshots of the dev branch.  They are used to develop a new feature or bug fix independent of the main development branch.  After initial development and testing, the code may be merged into dev.  Deploy one of these branches if you're interested in testing a specific new feature or bug fix.

### Update your copy of dev

Development occurs constantly.  The first thing you should do is update your copy of dev.  

1. Login to GitHub, then 

### Create the test branch

Your fork of cgm-remote-monitor probably contains a dev branch, and likely several others that are still under development.  Sometimes your fork will not have the branch you wish to test.  If not, you must first create the branch.

1. Login to GitHub, then go to your cgm-remote-monitor repository.
2. Switch to the dev branch

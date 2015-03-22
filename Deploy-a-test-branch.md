### Outline

1. Identify the test branch in the Nightscout repository
2. Update your dev branch
3. Create a test branch in your repository (if necessary)
4. Update your test branch
5. Deploy your test website
6. Website setup examples

### Identify the test branch

Choosing a test branch is easy.  Use the list below to help you understand how the repository is organized.

* dev - The dev branch will eventually feed the next release to master.  Dev is in constant development and changes often.  Not everything in dev makes it into master.  Deploy dev to test new features or bug fixes before they're pushed to a release branch.
* release/name - Release branches freeze a snapshot of the dev branch.  Releases are used for final testing before pushing to master.  At this stage, the focus is squashing last minute bugs.  Deploy the latest release branch to assist with final testing.  
* wip/name - The wip branches are snapshots of the dev branch.  They are used to develop a new feature or bug fix independently.  After initial development and testing, the code may be merged into dev.  Deploy one of these branches if you're interested in testing a specific new feature or bug fix during its development.

### Update your copy of dev

Development occurs constantly.  The first thing you should do is update your copy of dev.  Login to GitHub, then go to the [Update Fork Tool](http://nightscout.github.io/pages/update-fork/) and update your dev branch.

If your dev is up to date, you will see the message and star below.

![Fork Updated Image](http://www.nightscout.info/wp-content/uploads/2015/03/Screen-Shot-2015-03-22-at-2.06.14-AM.png)

If your dev needs an update, you will see a blue link similar to the image below.  

![Fork needs an update Image](http://www.nightscout.info/wp-content/uploads/2015/03/Screen-Shot-2015-03-22-at-2.17.26-AM.png)

Click the blue link and you will be taken to a GitHub screen.  Press the green "Create Pull Request" button.  Then in the lower right (may need to scroll), click the "Merge Pull Request" button, then the green "Confirm Merge" button.
 
### Create the test branch

This step is only required if your repository does not contain a copy of the branch you wish to test.  This is common with wip and release branches.  Switch to your dev branch, then create a new branch based on dev, using the same name as the branch you wish to test.

### Update your test branch

Use the [Update Fork Tool](http://nightscout.github.io/pages/update-fork/) to update your test branch.

### Deploy your test website

Deploy your test website to Azure, Heroku, or a local install if you prefer.

### Website Setup Examples

Here are a couple of deployment examples.

* Deploy site to Azure, Heroku, or local, use the Mongo URI and collection from your main website.  Setup the test site variables the same as your main site.  This works well for testing all UI features including Care Portal with your live data.
* Deploy new site to Heroku, adding a REST upload URL to your uploader device.  This keeps the website completely separate from your live Care Portal data.
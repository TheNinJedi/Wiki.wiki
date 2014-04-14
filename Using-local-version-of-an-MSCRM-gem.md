**Using Sourcing app as example app**

**1. Go to the temp directory of whatever app you are working on.**
```
cd code/sourcing/tmp/
```

**2. Clone the gem repo within the tmp directory.**
```
git clone git@github.com:BaseCampOps/pm_mscrm.git
```

**3. Make a local branch of the gem repo to work in and make changes in.**
```
git checkout -b "branch name"
```

**4. Make a remote tracking branch to correspond with your local branch.**
This enables you to use git to eventually merge the changes into master in stead of attempting to remember all the changes you made and then manually make those changes to master.
```
git push -u origin "branch name"
```

**5. Alter the apps gemfile to look at your local version in stead of the gem server version.**
```
# sourcing/Gemfile

# gem 'pm_mscrm', '~> 0.1.5'
gem 'pm_mscrm', path: 'tmp/pm_mscrm'
```

**6. Do work on the app including any changes to your local gem branch.**

####link_to the page i will create to outline the process of actually making changes to any of these MSCRM gems we have.

###When your work on the app and changes to the gem are complete:

**1. Go to your local gem repo within tmp and push any changes to your remote branch.**
You can merge any changes to master from there. Once you are sure that they work. And when the time comes.
```
cd sourcing/tmp/
git push
```

**2. Once you do eventually merge it to master you need to remember to re-point your gemfile at the gem server.**
```
# sourcing/Gemfile

gem 'pm_mscrm', '~> 0.1.5'
```

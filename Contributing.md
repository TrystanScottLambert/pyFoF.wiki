# Becoming a Collaborator

To beging collaborating, you need to be added as a collaborator to this repository. Simply reach out to one of the owners/maintainers for this access, either directly via a GitHub access request here via the web interface, or by pinging us on either,

* Victor Gueorguiev - victor.gueorg@gmail.com
* Trystan Lambert - trystanscottlambert@gmail.com

# Publishing Your First Changes

To publish your first changes, first download our repository locally via SSH (recommended). To do this, have your SSH keys setup with GitHub as per this official tutorial. Then, download the repository via terminal using,

```bash
git clone git@github.com:TrystanScottLambert/pyFoF.git
```

Now that you have this repository cloned, change directory to it using,

```bash
cd pyFoF
```

Before making changes, checkout the developer (dev) branch and make sure to pull the latest changes from this branch. Then checkout a new feature branch from here where your changes will go. Later in the following tutorials we will illustrate how to create pull requests via the web interface and how to properly tag and request reviews from the repository maintainers. For the previous steps, run the following to checkout dev, pull changes and create a new branch, where `my-feature-branch` is a short, yet descriptive, name for what you plan to implement,

```bash
git checkout origin/dev
git pull
git checkout -b my-feature-branch
```

Once you are done with your changes, add your files and commit them. We recommend making descriptive main commit messages for larger pushes to branches with detailed explanations on changes made. Feel free to use this as a template,

```bash
git add .
git commit -m "My short commit summary." -m "Changes committed: \n * My change 1 \n * My change 2 \n * My change 3"
git push
```

Above we have used `\n` and `*` characters to separate in bullet-point form the detailed list of changes we propose to incorporate in the repository. When running the push command the first time, likely git will prompt you with a suggested command to run in its place, since your `my-feature-branch` likely doesn't exist yet in the remote repository (origin), e.g.,

```bash
git push --set-upstream origin my-feature-branch
```

In terms of contribution, you are all set! Remember to always checkout and pull in the latest changes for each branch post merges of pull-requests and in general periodically as a best practice, in order to avoid nasty surprises and merge conflicts when collaborating, especially on the same branch.

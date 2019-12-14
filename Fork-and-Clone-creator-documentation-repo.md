For a detailed explanation of the fork and clone process, you can go to the [GitHub help page](https://help.github.com/en/github/getting-started-with-github/fork-a-repo#platform-linux).

* To fork the repository, go to the [oppia/creator-documentation](https://github.com/oppia/creator-documentation) page and click the **Fork** button located in the upper-right corner.
* You can now see **creator-documentation** among your repositories. It will be marked as forked from `oppia/creator-documentation`.
* To clone the repository to your local computer, open your command line program and run `git clone https://github.com/YOURUSERNAME/creator-documentation.git`
* We will configure remote repositories to keep your local repository, forked repository and main creator-documentation repository in sync. You can check your current remote repositories by typing `git remote -v`.
* Type the following to add creator-documentation as upstream: `git remote add upstream https://github.com/oppia/creator-documentation.git`.
* And we are done! You can access main creator-documentation repository using `git fetch upstream` and access your forked version using `git fetch origin`.
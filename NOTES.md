## Video 01 - Setup and Models

### Tip #1: Delete a commit on GitHub that is not on the local machine
While working on this project, I wanted to apply at a commit from the web browser. So I opened the README.md file and started editing it. Then I applied a commit right from the browser. However, I noticed the whole work was done on the wrong branch - the main. It was supposed to be done on the videos/01-setup-and-models branch instead. I needed to delete that commit.

The work was on GitHub, not on my local machine. To delete it I had to:
- pull the current state of the main branch to my local machine: git pull origin main
- make sure the said commit was on my local machine: git log
- hard-reset the commits to the parent commit using its hash: git reset --hard <hash-8-first-digits>
- force push the change to main branch in GitHub: git push --force-with-lease origin main

What does --force-with-lease do? **It prevents you from accidentally overwriting someone else's work on the remote branch.**
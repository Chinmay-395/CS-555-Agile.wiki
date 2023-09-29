# working with git

Step-1: `git clone <link to this repo>` to get the repo on your local <br>

Step-2: run the instructions for setting up python given in the readme <br>

step-3: create a different/new git branch for your task (usually it is called a "dev").<br>

step-4: add everything to that branch's git <br>
command to add: `git add <filename>`<br>
command to commit with a comment: `git commit -m <message of the commit>` <br>

step-5: Merging your code to the "main" branch<br>
    step-5.0: commit all the files into the dev branch of git<br>
    step-5.1: command `git checkout main` (since you are in the dev branch at your local you need to go to main)<br>
    step-5.2: command `git pull` (this will update your local code with all the latest working in the remote [or think globally])<br>
    step-5.3: command `git merge dev`<br>
    step-5.4: it should be successful<br>

step-6: repeat step-2 to step-6 till everything is completed <br>
<br>

*NOTE:* Keep your commits very small, don't add drastic changes all together, it's easier to find root cause if we have to trace back to a previous commit in the history
<br>

# IMPORTANT STEP

if you get an error called "MERGE CONFLICT" burn the your machine to the ground, immediately🔥💻.... 
Just kidding 😅 try fixing it yourself or wait for someone else to fix(but do raise the issue immediately, even if you think you can resolve it), I usually use an application called "gitkraken" to solve merge conflicts. 
If you are not aware of Merge Conflicts, best is to avoid which is highly unlikely although get a hang of it through tutorials online about it.
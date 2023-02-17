I can't seem to get past commit. It kept asking who I was and each time I identified who I was - I still couldn't pass. Below is a link to see a screenshot of what I was experiencing. What is the proper next step?

https://docs.google.com/document/d/1Aa5TtiH6KL9ujMV4zPHNAPMh75xfeIG0FVG9OlnWfIE/edit?usp=sharing 

jazzy@devserver201:~/201-Ops-Challenges$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   02
        new file:   helloworld.sh

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   02
        modified:   helloworld.sh

jazzy@devserver201:~/201-Ops-Challenges$ git add 02
jazzy@devserver201:~/201-Ops-Challenges$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   02
        new file:   helloworld.sh

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   helloworld.sh

jazzy@devserver201:~/201-Ops-Challenges$ git add helloworld.sh
jazzy@devserver201:~/201-Ops-Challenges$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   02
        new file:   helloworld.sh

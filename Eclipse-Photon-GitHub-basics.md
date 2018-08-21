# Connecting Eclipse to GitHub!

Steps:
1 - Copy the https address of our git repository.
<img/>
2 - Open Eclipse: write Git Repositories into "Quick Access" panel in the top right corner.
<img2/>
3 - A new window will appear located in the bottom left corner, choose the option to clone a repository.
4 - Paste the copied https address into the URI location. Enter your username and password.
5 - The contents of our repository should appear in the git repositories panel.
<img5/>
6 - Select the test01 project from the working tree (right-click) and import to your projects. It should appear in the package explorer from now on.

## Pulling from the repository.
Steps:
1 - Select the git repository from the Git Repositories panel (right-click) and click on "pull".
<img11/>
2 - Now you either have a message telling you that everything is up to date, or you can pull the changes that are not present on your local save. 
3 - If there are files that you don't yet have, you can pull them with rebase so you can work out the differences in both versions. After that, you can hit continue in the git staging menu, and you're done.

## Pushing to the repository
Steps:
1 - Select "push" just like pull before, and you can select which files you would like to stage. Click on these files located in the "Unstaged Changes" tab, and drag them to the "Staged Changes" tab.
<img12-1/>
2 - Add a brief description to your commit and click on commit and push.
<img12-2/>

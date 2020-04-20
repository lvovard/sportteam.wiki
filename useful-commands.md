clone repo

`   git clone https://review.gerrithub.io/lvovard/sportteam`


stage new changes

`   git add`


commit staged changes

`   git commit -m "xxxx"`


commit staged files on the previous commit

`git commit --amend`


rebase

`   git pull --rebase`


choose git version

`   git reset --hard xxxx`


push directly to master without gerrit review

`   git push origin master`


launch gerrit review
-   git push gerrit HEAD:refs/for/master
`   git push origin HEAD:refs/for/master`


close user story / issue in github project with commit comment

`   fixed #x (where x is the id of project issue)`

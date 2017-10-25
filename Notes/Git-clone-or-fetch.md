```sh
git clone file:///D/Code/Personal/Firestorm Firestorm.github --depth 3

cd Firestorm.github

git fetch file:///D/Code/Personal/Firestorm


git filter-branch --commit-filter ^
"export GIT_AUTHOR_NAME=\"Connell\";^
export GIT_AUTHOR_EMAIL=connellsharp@gmail.com;^
export GIT_COMMITTER_NAME=\"Connell\";^
export GIT_COMMITTER_EMAIL=connellsharp@gmail.com;^
git commit-tree \"$@\"" -f

pause
```
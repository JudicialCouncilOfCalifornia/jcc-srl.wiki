```
# check live config diff
terminus backup:create jcc-srl.live --element=db
terminus backup:create jcc-srl.develop --element=db
terminus backup:create jcc-srl.epic-forms --element=db
git fetch --all
git checkout master
git pull 
git merge develop
git tag 1.5.0
# review code tree 
git diff 1.4.0 1.5.0 # or https://github.com/chapter-three/jcc-srl/compare/master...develop?expand=1
git push
# Wait for circle ci to finish on dev
# https://app.circleci.com/pipelines/github/chapter-three/jcc-srl
drush updb
drush cim 
```
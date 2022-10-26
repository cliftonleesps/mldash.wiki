## How to use the gh library to create a PR

```
library(gh)  
gh("POST /repos/{owner}/{repo}/pulls", owner = "jbryer", 
repo = "mldash", base="master", head="cliftonleesps:master", 
head_repo="mldash", body="sample pr request from gh client", 
title="Sample PR Title")
```
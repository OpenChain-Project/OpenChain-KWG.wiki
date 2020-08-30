develop branch의 수정 사항에 대한 [Review와 Test](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/Review%EC%99%80-Test-%EC%A0%88%EC%B0%A8-%EB%B0%8F-%EB%B0%A9%EB%B2%95)가 완료되었으면 이를 master branch에 반영하고 deploy합니다.

## Master branch merge

먼저 origin이 OpenChain-Project repository임을 확인 합니다.

```
$ git remote -v
origin  https://github.com/OpenChain-Project/OpenChain-KWG.git (fetch)
origin  https://github.com/OpenChain-Project/OpenChain-KWG.git (push)
```

master branch로 checkout하고 origin/master를 pull합니다. 
```
$ git checkout master
$ git pull origin/master
```

그 상태에서 origin/develop을 master branch에 merge하고, origin remote에 push합니다.

```
$ git merge origin/develop
$ git push origin master
```




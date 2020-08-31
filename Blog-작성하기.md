OpenChain KWG 웹사이트 > 메뉴 > **Blog** 에는 OpenChain 뉴스 및 Tech Blog를 작성할 수 있습니다. 아래 절차를 참고하세요.  

## 소스 코드 다운로드

다음 안내에 따라 로컬 PC에 OpenChain KWG 웹사이트의 소스 코드를 다운로드합니다. : [소스 코드 다운로드](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/Git-Workflow#%EC%86%8C%EC%8A%A4-%EC%BD%94%EB%93%9C-%EB%8B%A4%EC%9A%B4-%EB%A1%9C%EB%93%9C)

## Blog 코드 위치

[blog](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog) 내용에 대한 코드는 다음 디렉토리에 위치합니다. 

```
$ cd content/ko/blog/
$ ls
_index.md  news tech
```

여기에는 하나의 [_index.md](https://github.com/OpenChain-Project/OpenChain-KWG/blob/master/content/ko/blog/_index.md) 파일과 두개의 디렉토리([news](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog/news), [tech](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog/tech))가 있습니다. 

## Blog 작성하기

### 영역 선택

현재 blog는 두 영역으로 구성됩니다. 

1. News : Open Source Trend / 소식, OpenChain 뉴스, OpenChain KWG 근황 등
2. Tech : Open Source, Compliance, Tool 등 기술 블로그

작성하고자 하는 영역 디렉토리 ([news](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog/news), [tech](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog/tech)) 하위에 블로그를 작성하세요. 

### 작성하기

작성하고자 하는 영역 디렉토리 (예: [news](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog/news)) 하위에 작성할 블로그를 위한 디렉토리를 생성합니다. 쉽게하려면 [/sample-post](https://github.com/OpenChain-Project/OpenChain-KWG/tree/master/content/ko/blog/news/sample-post) 디렉토리를 Copy하세요. 

```
$ cd blog/news/
$ cp -R ./sample-post/ ./myblog01
```

생성한 디렉토리 내에는 기본적으로 index.md 파일이 있어야 합니다. 그리고, 블로그 작성에 필요한 이미지 파일 등을 위치시킵니다. 

index.md 파일은 Markdown 형태이며 상단의 헤더 영역과 본문 영역으로 구분됩니다. 

헤더 영역 작성은 다음 페이지를 참고하세요. : [Index 페이지 헤더 영역 (Blog)](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/Index-%ED%8E%98%EC%9D%B4%EC%A7%80-(%EC%98%88:-_index.md)-%ED%97%A4%EB%8D%94-%EC%98%81%EC%97%AD-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0#index-%ED%8E%98%EC%9D%B4%EC%A7%80-%ED%97%A4%EB%8D%94-%EC%98%81%EC%97%AD-blog)

그리고, 블로그 본문을 Markdown 문법에 맞추어 작성합니다. 필요에 따라 파일과 그림을 첨부합니다. 

* [파일 첨부와 그림 보여주기](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/%ED%8C%8C%EC%9D%BC-%EC%B2%A8%EB%B6%80%EC%99%80-%EA%B7%B8%EB%A6%BC-%EB%B3%B4%EC%97%AC%EC%A3%BC%EA%B8%B0)


## 수정 사항 확인하기

[로컬에서 웹사이트 구동하기](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/%EB%A1%9C%EC%BB%AC%EC%97%90%EC%84%9C-%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%EA%B5%AC%EB%8F%99%ED%95%98%EA%B8%B0)를 해보면 수정 사항이 정상적으로 동작하는지 확인할 수 있습니다. 

(개발환경 구성이 수월하지 않은 경우, 수정 사항 확인하는 부분은 생략하세요.)

## 영문 페이지 반영하기

국문 페이지 내용 작성을 완료하였으면 다음 안내에 따라 이를 영문 페이지에도 반영하세요. : [영문 페이지 작성](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/%EC%9B%B9%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%98%81%EB%AC%B8-%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%9E%91%EC%84%B1)

(영문 페이지에 반영할 필요가 없는 내용일 경우, `영문 페이지 반영하기`는 스킵합니다.)

## 수정 사항 반영 요청하기

추가 / 수정을 완료하면 Pull Request하여 반영을 요청합니다. OpenChain KWG 관리자가 Review후 Merge / Deploy합니다. 

Pull Request는 [Git Workflow](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/Git-Workflow)를 참고하여 [Step 5](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/Git-Workflow#step-5-commit) ~ [Step 7](https://github.com/OpenChain-Project/OpenChain-KWG/wiki/Git-Workflow#step-7-create-a-pull-request)을 수행하세요. 


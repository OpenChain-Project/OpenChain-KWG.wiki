OpenChain KWG 웹사이트 내 문서들은 Index 페이지(예: [_index.md](https://github.com/OpenChain-Project/OpenChain-KWG/blob/master/content/ko/meeting/1st/_index.md))에 의해 작성됩니다. 

## Index 페이지 헤더 영역 (일반 문서)

이러한 Index 페이지는 Markdown 형식이며, 파일 상단에는 다음과 같은 형식의 헤더 영역이 있습니다. 

```
title: "1st Meeting"
linkTitle: "1st Meeting"
weight: 1
date: 2019-11-04
type: docs
description: >
  OpenChain Specification을 준수하고자 하는 기업 간 방법 논의 및 공유
```

각 항목의 내용은 다음과 같습니다. 

* title : 문서의 제목이며, 웹사이트 화면 상단의 Title 영역에 표시됩니다. 
* linkTitle : 메뉴 이름으며, 웹사이트 좌측의 메뉴바 영역에 표시됩니다. (작성하지 않을 경우, title 값이 메뉴바에 표시됩니다.)
* weight: weight 값에 따라 화면 좌측메뉴 영역에 보여질 순서가 정해집니다. 
* date : 문서 작성일을 기재하세요. (Optional)
* type : docs -> 이 부분은 수정하지 마세요. type은 docs로 되어 있어야 합니다. 
* description: 페이지에 대한 설명이며 웹사이트 화면 상단의 Title 영역 바로 아래에 표시됩니다. 

이상의 내용을 고려하여 Index 페이지(예: [_index.md](https://github.com/OpenChain-Project/OpenChain-KWG/blob/master/content/ko/meeting/1st/_index.md))를 작성/수정할때는 이 헤더 영역을 페이지 내용에 맞게 수정하시기 바랍니다. 

## Index 페이지 헤더 영역 (Blog)

블로그 작성 시 Index 페이지 헤더 영역은 [일반 페이지의 경우](#index-페이지-헤더-영역-일반-문서)에서 몇 개의 항목이 추가됩니다. 

```
---
date: 2020-08-29
title: "The sample blog post"
linkTitle: "Sample blog post"
description: "The Docsy Hugo theme lets project maintainers and contributors focus on content, not on reinventing a website infrastructure from scratch"
author: Riona MacNamara ([@rionam](https://twitter.com/bepsays))
resources:
- src: "**.{png,jpg}"
  title: "Image #:counter"
  params:
    byline: "Photo: Riona MacNamara / CC-BY-CA"
---
```

* author : 저자 정보이며, 블로그 상단에 **By Riona MacNamara (@rionam) **와 같은 형태로 표시됩니다. (예: [Sample blog post](https://openchain-project.github.io/OpenChain-KWG/blog/2020/08/29/the-sample-blog-post/)
* resource : 아래에서 설명합니다.

### resources 를 이용하여 이미지에 출처 및 라이선스 표시하기

Index 페이지 헤더 영역 내 **resources** 값을 다음과 같이 작성하고, 이미지 파일(png, jpg)을 Index 페이지 파일(예: _index.md)와 같은 위치의 디렉토리에 위치시키세요.

```
resources:
- src: "**.{png,jpg}"
  title: "Image #:counter"
  params:
    byline: "Photo: Riona MacNamara / CC-BY-CA"
```

그리고 Index 페이지 작성 중 이미지를 표시하고자 하는 부분에 다음과 같이 작성하세요. 

```
{{< imgproc sunset(이미지파일 이름) Fill "600x300" >}}
Fetch and scale an image in the upcoming Hugo 0.43.
{{< /imgproc >}}
```

사진 하단에 이미지에 다한 설명(예: Fetch and scale an image in the upcoming Hugo 0.43.)과 출처/라이선스 (예: Photo: Riona MacNamara / CC-BY-CA)가 이미지에 표시됩니다. (예: [Including images](https://openchain-project.github.io/OpenChain-KWG/blog/2020/08/29/the-sample-blog-post/#including-images))


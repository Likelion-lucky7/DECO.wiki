
![github-flow](https://user-images.githubusercontent.com/119571031/225786117-5477f758-0cc9-47d9-b49e-21d95a3c68ee.png)

test tool을 사용하지 않아서 main에서 test라는 브랜치를 만듦

1. test 브랜치를 기본으로 각자 브랜치 생성
2. 작업 후 push -> Pull Request
3. review <br/>
3-1. 수정할 사항이 있으면 수정 후 push <br/>
3-2. 수정할 사항이 없다면 2명 이상의 찬성으로 merge
4. test 브랜치 pull 후 테스트
5-1. 오류가 없다면 main브랜치로 PR 후 merge
5-2. 오류가 있으면 해당 브랜치 또는 수정용 브랜치에서 수정 후 PR, merge -> 다시 4번으로
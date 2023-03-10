<html>
<body>
<!--StartFragment--><p>Type(제목) 작성 규칙</p>
<ul>
<li>자주 쓰는 것만 뽑아서 정렬 → 최대한 다양하게
<ul>
<li><code>A11y</code> : 접근성 관련</li>
<li><code>Chore</code> : 로직상의 변화가 아닌 단순 코드 수정 (세미콜론 수정 등)</li>
<li><code>BugFix</code> : 버그 발견 및 수정</li>
<li><code>Docs</code> : 문서 작성 및 수정 (<a href="http://readme.md">readme.md</a> 수정 등)</li>
<li><code>Deploy</code>: 배포 관련</li>
<li><code>Refactor</code> : 코드의 리팩토링</li>
<li><code>Style</code> : 컴포넌트 스타일 및 테마 변경 등의 수정 사항</li>
<li><code>Feat</code> : 새로운 기능 추가</li>
<li><code>Add</code>:  기능에 대한 추가적인 작업</li>
<li><code>Comment</code>: 주석 추가 및 변경</li>
<li><code>Rename</code> : 파일명 또는 폴더명, 기능의 이름 수정</li>
<li><code>Remove</code>:  파일 삭제만 진행한 경우</li>
<li><code>Setting</code> : Eslint, dependency, config 파일 등의 수정 사항</li>
</ul>
</li>
</ul>
<p>📒 <strong>제목</strong></p>
<p>&lt;aside&gt;
📢 1. 최대 50글자 이내로 작성
2. 영문 표기 시 동사원형을 가장 앞에 명시(첫 글자는 대문자)
3. 한글 표기 시 “수정”,”추가” 등의 명령어로 시작
4. 개조식 구문으로 작성</p>
<p>&lt;/aside&gt;</p>
<p>&lt;aside&gt;
📝 예시1
Feat: “추가 채팅기능 구현”</p>
<p>&lt;/aside&gt;</p>
<p>&lt;aside&gt;
📝 예시2
Docs: “Edit <a href="http://README.md">README.md</a> 수정”</p>
<p>&lt;/aside&gt;</p>
<ul>
<li>
<p>Body(본문) 작성 규칙</p>
<p>:  코드를 <strong>무엇을+왜</strong> 변경했는지 설명</p>
<p>&lt;aside&gt;
📢 1.  한 줄 당 최대 72자 이내로 작성
2.  줄 수 제한없이 최대한 상세히 작성
3.  <strong>어떻게 변경 했는지</strong> 보다 <strong>무엇을 변경했는지</strong>, <strong>왜 변경했는지</strong> 설명</p>
<p>&lt;/aside&gt;</p>
<p>&lt;aside&gt;
📝 예시1
채팅방 Entity 및 Dto 생성
채팅 Controller 생성
WebSocketConfiguration 작성</p>
<p>&lt;/aside&gt;</p>
<p>&lt;aside&gt;
📝 예시2
최신화된 API 기반으로 API 명세서 수정</p>
<p>&lt;/aside&gt;</p>
</li>
<li>
<p>Footer(꼬리말) 작성 규칙</p>
<p>: 유형과 이슈로 구성 “유형: #이슈no” 형태</p>
<p>&lt;aside&gt;
📢 1.  꼬리말은 Optional(없으면 안적어도 🙆‍♀️)
2.  여러 개의 이슈 번호를 적을 때는 쉼표로 구분</p>
<p>&lt;/aside&gt;</p>


이슈 유형 | 의미
-- | --
Fixes | 이슈 수정중(해결 중)
Resolves | 이슈 해결 완료
Ref | 참고해야할 이슈
Related to | 해당 커밋에 관련된 이슈번호


<p>&lt;aside&gt;
📝 예시
Ref: #23
Related to: #1</p>
<p>&lt;/aside&gt;</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>Type(제목) 작성 규칙

- 자주 쓰는 것만 뽑아서 정렬 → 최대한 다양하게
    - `A11y` : 접근성 관련
    - `Chore` : 로직상의 변화가 아닌 단순 코드 수정 (세미콜론 수정 등)
    - `BugFix` : 버그 발견 및 수정
    - `Docs` : 문서 작성 및 수정 ([readme.md](http://readme.md/) 수정 등)
    - `Deploy`: 배포 관련
    - `Refactor` : 코드의 리팩토링
    - `Style` : 컴포넌트 스타일 및 테마 변경 등의 수정 사항
    - `Feat` : 새로운 기능 추가
    - `Add`:  기능에 대한 추가적인 작업
    - `Comment`: 주석 추가 및 변경
    - `Rename` : 파일명 또는 폴더명, 기능의 이름 수정
    - `Remove`:  파일 삭제만 진행한 경우
    - `Setting` : Eslint, dependency, config 파일 등의 수정 사항

📒 **제목**

<aside>
📢 1. 최대 50글자 이내로 작성
2. 영문 표기 시 동사원형을 가장 앞에 명시(첫 글자는 대문자)
3. 한글 표기 시 “수정”,”추가” 등의 명령어로 시작
4. 개조식 구문으로 작성

</aside>

<aside>
📝 예시1
Feat: “추가 채팅기능 구현”

</aside>

<aside>
📝 예시2
Docs: “Edit [[README.md](http://readme.md/)](http://README.md) 수정”

</aside>

- Body(본문) 작성 규칙
    
    :  코드를 **무엇을+왜** 변경했는지 설명
    
    <aside>
    📢 1.  한 줄 당 최대 72자 이내로 작성
    2.  줄 수 제한없이 최대한 상세히 작성
    3.  **어떻게 변경 했는지** 보다 **무엇을 변경했는지**, **왜 변경했는지** 설명
    
    </aside>
    
    <aside>
    📝 예시1
    채팅방 Entity 및 Dto 생성
    채팅 Controller 생성
    WebSocketConfiguration 작성
    
    </aside>
    
    <aside>
    📝 예시2
    최신화된 API 기반으로 API 명세서 수정
    
    </aside>
    
- Footer(꼬리말) 작성 규칙
    
    : 유형과 이슈로 구성 “유형: #이슈no” 형태
    
    <aside>
    📢 1.  꼬리말은 Optional(없으면 안적어도 🙆‍♀️)
    2.  여러 개의 이슈 번호를 적을 때는 쉼표로 구분
    
    </aside>
    
    | 이슈 유형 | 의미 |
    | --- | --- |
    | Fixes | 이슈 수정중(해결 중) |
    | Resolves | 이슈 해결 완료 |
    | Ref | 참고해야할 이슈 |
    | Related to | 해당 커밋에 관련된 이슈번호 |
    
    <aside>
    📝 예시
    Ref: #23
    Related to: #1
    
    </aside>
## 24/06/17(월) 회의

![다운로드.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b5df8ca9-ce3d-4838-a145-53af9273b0db/db3b0e6f-3177-47ed-b487-12537b2ea6b2/%E1%84%83%E1%85%A1%E1%84%8B%E1%85%AE%E1%86%AB%E1%84%85%E1%85%A9%E1%84%83%E1%85%B3.jpeg)

### 프로젝트 워크플로우

1. **깃허브 브랜치 관리**
    - 이슈 생성 후 관련 브랜치를 만들어 작업 진행
    - 페이지 별 CSS 스타일링
2. **깃 컨벤션 준수(스택, 컨벤션 정리 문서에 있음) -** [https://seoyoonyi.notion.site/50d82cf55d394c558aa74f5c6be7154d?pvs=4](https://www.notion.so/50d82cf55d394c558aa74f5c6be7154d?pvs=21)
    
<img src="https://github.com/user-attachments/assets/ba1049b3-8596-41c3-ae60-41073ab3a527" width="600">
    

### 페이지 할당

- **메인 페이지**: 난아님 (여건이 되면 '내정보' 항목 CSS도 추가 작업)
- **구성원 페이지**: 해석님
- **프로필 페이지**: 다은님
- **근무/휴가 페이지**: 서윤님
- **로그인 페이지**: 후순위로 미뤄두기

### 개발 지침

- 모든 페이지가 완성된 후에 PR(풀 리퀘스트) 진행
- 필요 시 자바스크립트 파일 추가 생성 (예: 모달 기능)

### 반응형 디자인 지침

- **미디어 쿼리 설정**
    - 모바일
    - 타블렛: 768px
    - 데스크탑: 1200px

### 불확실한 사항이나 모르는 것 있을 때는 팀원들에게 태그하여 질문 (태그하지 않으면 알림이 가지 않음)



<br /> 
<br /> 


## 24/06/17(목) 회의
### 도움 요청 방법

- 코드를 수정하고 있었는데 뭔가 잘 안될때
1. `git stash` (커밋은 아님)
2. git checkout -b help/profile(이름) ← 이게 새 브랜치 생성하고 바로 이동한거
3. `git stash apply` (어플라이하면 브랜치로 들어간다)
4. `git add .` 
5. `git commit -m "도와주세요..."`
6. `git push origin help/profile`
7. git checkout 원래브랜치
8. `git stash pop`
9. 추가로) 저희 issue 어느 부분이 원하는대로 안되는지(캡쳐 등) 첨부

---

### 폴더구조 정하기

```
project-root/
│
├── server/
│  
├── public/                   
│   ├── images/               ✅ 공지사항 이미지
│   ├── icons/                ✅ 아이콘(다양한 색상의 아이콘을 포함)
│   └── favicon.ico           ✅ 파비콘   
│
├── src/                      
│   ├── components/           ✅ 예시로 몇 개의 폴더를 만들어보았고, 추가로 더 많은 폴더를 생성할 예정입니다.
│   │   ├── Header/           
│   │   │   ├── Header.css
│   │   │   └── Header.js
│   │   └── Nav/           
│   │       ├── Nav.css
│   │       └── Nav.js
│   │       
│   ├── pages/                ✅ 예시로 몇 개의 폴더를 만들어보았고, 추가로 더 많은 폴더를 생성할 예정입니다. 
│   │   ├── Home/           
│   │   │   ├── Home.css
│   │   │   └── Home.js
│   │   └── Members/           
│   │       ├── Members.css
│   │       └── Members.js
│   │
│   ├── stores/                
│   └── layouts/
│
├── index.html                
└── README.md                 
```

---

### 클래스 형식

```
class		Layout {
	constructor(contents){}
	❌ 메서드 선언 방식
	changeContents(newContents){
		this.contents = newContents
	}
	
	✅ 클래스 필드 화살표 함수 방식
	changeContents = () => {}
	
	✅ render는 맨밑에 위치
	render() => {}  
}
```

---

### 난아님 과제

- ~~Git을 사용하여 'help' 브랜치를 생성하고, ‘CSS Flex’ 이슈를 공유하기~~
- ~~오늘까지 CSS 작업 완료 예정~~
- 자바스크립트 클래스에 대해 공부하고, 모르는 것이 있으면 질문
- 클래스 코드 보면서 해석해보기

### 금요일 <퍼블리싱 → 메인저장소 옮기기>역할 분담

- **헤더 컴포넌트**: 다은님 담당
- **네비게이션 컴포넌트**: 해석님 담당
- **레이아웃 클래스**: 서윤님 담당

### 계획된 작업 및 일정

- **다음 주**
    - 메인 앱을 불러오고, 각 페이지를 생성하여 라우팅 설정
    - 각 페이지에 포함된 컴포넌트를 세분화하고 스크립트 작업 진행
- **더미 데이터**
    - 다은님께서 주말에 더미 데이터를 만들어 오실 예정
    - JS 작업이 시작될 때 사용 가능
    - 도움이 필요할 경우 요청하기(GPT4 하나 준비되어 있음)
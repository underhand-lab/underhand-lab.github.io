# underhand-lab.github.io

[언더핸드 연구소 사이트](https://underhand-lab.github.io)의 문서 저장소입니다. `main`에 push하면 GitHub Actions가 [Underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

## 구조

```
configure.yaml        사이트 이름, 이메일, 아이콘, CSS
page.yaml             페이지 주소와 구역
style.css             기본 모양에 덧씌우는 CSS
docs/
├ 소개.md, cv-val.md, sit-val.md    첫 화면의 소개
├ projects/                         프로젝트 상세 페이지
├ blog/                             블로그 글. 다른 사이트의 글은 누르면 그 주소로 넘어간다
└ redirects/                        예전 주소를 넘기는 페이지
```

프로젝트를 추가하려면 `docs/projects/`에 `야구` 태그를 적은 `.md`를 넣습니다. 미리보기, 썸네일, 버튼은 옆에 이름이 같은 `.yaml`로 적습니다.

## 내 컴퓨터에서 보기

Node.js 22 이상이 필요합니다.

```bash
npx github:chess-freak/underpromotion preview
```

설정 방법은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/main/docs/writing.md), [페이지 구성](https://github.com/chess-freak/underpromotion/blob/main/docs/page.md), [사이트 정보와 모양](https://github.com/chess-freak/underpromotion/blob/main/docs/configure.md) 문서에 있습니다.

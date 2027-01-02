# underhand-lab.github.io

[언더핸드 연구소 사이트](https://underhand-lab.github.io)의 문서 저장소입니다. `main`에 push하면 GitHub Actions가 [Underpromotion](https://github.com/chess-freak/underpromotion) 빌더로 사이트를 만들어 배포합니다.

## 구조

```
configure.yaml        사이트 이름, 이메일, 아이콘, CSS
page.yaml             페이지 주소와 구역
style.css             기본 모양에 덧씌우는 CSS
themes/               Marp 테마 (첫 화면 home.css, 상세 project.css)
docs/
├ 연락.md                          첫 화면의 연락 (소개 문구는 page.yaml의 intro)
├ 프로젝트.md, 프로젝트-세로.md      첫 화면의 프로젝트 슬라이드 (가로, 세로 화면용)
├ projects/                         프로젝트 상세 슬라이드 (이름-세로.md는 세로 화면용)
├ blog/                             블로그 글. 다른 사이트의 글은 누르면 그 주소로 넘어간다
└ redirects/                        예전 주소를 넘기는 페이지
```

프로젝트를 추가하려면 `docs/projects/`에 `.md`를 넣습니다. 미리보기, 썸네일, 버튼은 옆에 이름이 같은 `.yaml`로 적습니다. 첫 화면에 소개하려면 `프로젝트.md`와 `프로젝트-세로.md`에 한 장씩 더합니다.

빌더는 `.github/workflows/site.yml`에서 `v1.4.0`으로 고정해 둡니다. 올릴 때는 아래 명령의 버전도 함께 바꿉니다.

## 내 컴퓨터에서 보기

Node.js 22 이상이 필요합니다.

```bash
npx github:chess-freak/underpromotion#v1.4.0 preview
```

설정 방법은 빌더의 [글 쓰기](https://github.com/chess-freak/underpromotion/blob/v1.4.0/demo/docs/설명서/writing.md), [페이지 구성](https://github.com/chess-freak/underpromotion/blob/v1.4.0/demo/docs/설명서/page.md), [사이트 정보와 모양](https://github.com/chess-freak/underpromotion/blob/v1.4.0/demo/docs/설명서/configure.md) 문서에 있습니다.

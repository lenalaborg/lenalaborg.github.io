# lenalaborg.github.io

LENA 문서 사이트. 버전별 매뉴얼(HTML)과 다운로드용 PDF 를 게시한다.

## 신규 버전 반영

### 자동 반영 (권장)

lena-docs 저장소의 Claude Code 명령 두 개로 반영한다. `/lena-docs-prepare` 는 lena-docs 준비(버전, 릴리즈노트, 커밋)를, `/lena-docs-publish` 는 아래 "수동 반영" 의 1~5 단계와 lena 프로젝트 PDF 교체, 두 저장소 커밋까지 처리한다. push 는 직접 한다.

1. lena-docs 에서 Claude Code 를 열고 `/lena-docs-prepare` 를 실행한다. 버전(`src/main/asciidoc/ko/_attributes.adoc` 의 `:lena-version:`)을 바꾸고, 붙여넣은 릴리즈노트 내용으로 `release-note/{version}/release_note_{version}.adoc` 를 만들어 커밋한다.
2. lena-docs 를 push 한다.
3. Jenkins `document-build` 를 빌드하고, 파일 서버에서 빌드 결과 폴더를 zip 으로 받아 lena-docs 최상위의 `jenkins-artifacts/` 폴더에 그대로 넣는다. (`README.md` 외에 이전에 받은 파일은 지운다)
4. `/lena-docs-publish` 를 실행한다. lena-docs 준비가 끝나지 않았으면(커밋·push 안 됨, 산출물이 최신 커밋 빌드가 아님, PDF 이미지 누락 등) 아무것도 반영하지 않고 멈춘다.
5. lenalaborg.github.io 와 lena 를 push 한다.

처음 하는 사람은 lena-docs 의 `RELEASE_GUIDE.md` 를 순서대로 따라 한다. (사전 준비, 입력 형식, 확인할 것, 오류별 조치)
명령이 하는 일과 검사 항목은 lena-docs 의 `.claude/skills/lena-docs-prepare/SKILL.md`, `.claude/skills/lena-docs-publish/SKILL.md` 참고.

### 수동 반영

`{version}` 은 `1.3.4.8`, `1.3.5_R1` 형식, `{minor}` 는 앞 세 자리(`1.3.4`, `1.3.5`)다.

#### 1. 메뉴 md 파일 생성
이전 버전 디렉토리를 복제한 뒤 버전 문자열과 `weight` 를 바꾼다.
weight 는 버전의 마지막 숫자다. (`1.3.4.8` → 8, `1.3.5_R1` → 1, `1.3.5_R2` → 2)

- html: `/content/ko/docs/{minor}/{version}/` 에 `_index.md`, `installation.md`, `userguide.md`
- pdf: `/content/ko/download/{minor}/{version}/` 에 `_index.md`
- 새 minor 버전이면 `/content/ko/docs/{minor}/_index.md`, `/content/ko/download/{minor}/_index.md` 도 만든다. (이전 minor 의 `_index.md` 에서 title 만 변경)

#### 2. 화면용 html 파일 추가
경로: `/static/ko/_includes/{version}/`

| 원본 | 파일명 |
|---|---|
| Jenkins 산출물 `000.installation_vmhost.html` | `000.installation_vmhost.html` |
| Jenkins 산출물 `manual_enterprise.html` | `manual_enterprise.html` |
| Jenkins 산출물 `release_note.html` (lena-docs 에 릴리즈노트 adoc 이 있어야 생성됨) | `release_note.html` |

#### 3. html 파일 내 이미지 경로 수정
`../resources/static` → `/resources/{version}/static`

#### 4. html 에서 참조할 이미지 추가
lena-docs 의 `/src/main/resources/static/images` 디렉토리를 `/resources/{version}/static/images` 로 복사한다.

#### 5. 다운로드용 PDF 파일 추가
경로: `/resources/{version}/pdf/`

- `LENA_Brochure.pdf` 는 이전 버전 디렉토리에서 복제
- Jenkins 산출물의 PDF 8개
> - LENA_Installation_Container_v1.3.pdf
> - LENA_Installation_Enterprise_v1.3.pdf
> - LENA_Installation_Standard_v1.3.pdf
> - LENA_Installation_VM_v1.3.pdf
> - LENA_Manual_Container_v1.3.pdf
> - LENA_Manual_Enterprise_v1.3.pdf
> - LENA_Manual_Standard_v1.3.pdf
> - LENA_Manual_VM_v1.3.pdf

`LENA_Patch_Manual_v1.3.pdf`, `patch_manual.html`, `getting-started/` 산출물은 게시하지 않는다.

PDF 를 올리기 전에 그림이 들어 있는지 확인한다. 빌드에서 이미지를 찾지 못하면 그림 자리에 `[image] | 이미지경로` 문구만 들어간다.

### 설치파일에 최신 pdf 파일 반영 (lena 프로젝트)
경로: `lena-server/lena-manager/src/main/webapp/resources/docs`
방법: Jenkins 산출물의 PDF 로 교체한다. (1.3.4.0 이후 버전부터 적용대상)
> - LENA_Installation_Container_v1.3.pdf
> - LENA_Installation_VM_v1.3.pdf
> - LENA_Manual_Container_v1.3.pdf
> - LENA_Manual_VM_v1.3.pdf

## 참고: git pull/push 시 SSL 오류
사내망에서 `SSL certificate problem: self-signed certificate in certificate chain` 오류가 나면 Windows 인증서 저장소를 쓰도록 설정한다.

```bash
git config --global http.sslBackend schannel
```

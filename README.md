# dlwldP.github.io

백엔드 · 클라우드 인프라 개발자 포트폴리오 — **https://dlwldp.github.io**

Jekyll + [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마 기반의 한 페이지 포트폴리오입니다.

## 내용 수정

화면의 내용은 모두 `_data/` 파일에서 나옵니다.

| 파일 | 내용 |
| --- | --- |
| `_data/projects.yml` | 프로젝트 카드 (`rank`: 대표 프로젝트 순서, `category`: 부가 프로젝트 분야, `live: true`: Live 배지, `notice`: 안내 한 줄, `highlights`: 핵심 포인트, `metrics`: 운영 지표) |
| `_data/categories.yml` | 부가 프로젝트 분야 이름 · 순서 |
| `_data/career.yml` | 경력 타임라인 (오래된 순으로 작성, 화면에는 최신순) |
| `_data/education.yml` | 학력 |
| `_data/certifications.yml` | 자격 |
| `_data/writing.yml` | 기술 글 (연재별 최신 글, 연락처 카드 아래) |
| `_data/skills.yml` | 기술 스택 (GitHub 프로필 README와 같은 항목 유지) |
| `_data/domains.yml` | 업무 도메인 |
| `_config.yml` | 사이트 제목 · 설명 · 연락처 이메일 |

각 파일 맨 위 주석에 작성 규칙이 있습니다.

### 영어 버전 (`/en/`)

상단바 오른쪽 KO | EN 스위치로 한국어(`/`)와 영어(`/en/`)를 오갑니다.

- 영어 내용은 `_data/en/`에 같은 파일 이름 · 같은 구조로 있습니다. 한국어 파일을 고치면 영어 파일도 같이 고쳐 주세요 (순서 · rank · category · 링크 · 기술 스택은 똑같이, 글만 영어로).
- 제목 · 버튼 같은 화면 고정 문구는 `_data/ui.yml`의 `ko` / `en`에 있습니다.

## 로컬 실행

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## 배포

`main` 브랜치에 push하면 GitHub Actions(`.github/workflows/pages-deploy.yml`)가 빌드 · 검사 후 GitHub Pages에 배포합니다.

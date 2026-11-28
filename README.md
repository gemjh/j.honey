# j.honey
데이터・AI 엔지니어로 지원하며 만든 개인 포트폴리오 사이트입니다.
이력서, 경력기술서, 자기소개서, 종합 포트폴리오를 웹에서 보고 PDF·Word·PPT로 받을 수 있습니다.

🔗 사이트: <https://gemjh.github.io/j.honey/>

## 볼 수 있는 내용
- **이력서 · 경력기술서**: 웹에서 보기, PDF 받기
- **자기소개서**: 지원 동기 등 문항별 본문, PDF/Word 받기
- **종합 포트폴리오**: Word 문서와 발표 슬라이드 3종(mono / night / journal)

## 폴더 구조
| 경로 | 내용 |
|---|---|
| `index.html`, `assets/` | 빌드된 사이트(React + Vite) |
| `files/` | 다운로드용 PDF · DOCX · PPTX |
| `preview/`, `preview3/` | 문서 미리보기 이미지 |
| `og-image.png`, `favicon.svg`, `photo.jpg` | 공유 썸네일, 아이콘, 프로필 사진 |
| `404.html`, `.nojekyll`, `robots.txt` | GitHub Pages 설정 |

## 배포
이 저장소는 빌드 결과물만 담고 있으며, GitHub Pages로 그대로 서비스됩니다.
`.nojekyll` 파일이 있어서 Jekyll 처리 없이 그대로 배포됩니다.

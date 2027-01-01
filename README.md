# IdeaWider Sitemap Host

IdeaWider(`https://ideawider.pages.dev/`)의 사이트맵을 Google Search Console 이 접근할 수 있도록 그대로 옮겨 두는 공개 저장소입니다.
공개 파일은 아래뿐이며, 블로그 소스코드·키·개인정보는 들어 있지 않습니다.

- `sitemap.xml` — `https://ideawider.pages.dev/sitemap.xml` 원문 복사본
- `index.html` — noindex 안내 한 줄
- `.nojekyll` — Jekyll 처리 방지
- `google9576777a44c333a2.html` — Google Search Console 소유확인 파일 (삭제하지 말 것)

## 동기화

블로그에 새 글이 발행되어 `https://ideawider.pages.dev/sitemap.xml` 이 바뀌면 `sitemap.xml` 도 같은 내용으로 바꿔 커밋합니다.

    curl -fsSL https://ideawider.pages.dev/sitemap.xml -o sitemap.xml
    git commit -am "Sync sitemap.xml" && git push

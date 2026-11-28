# 바뀐 내용 · Changelog

최근 것부터 적습니다(날짜는 한국 시간). 서버 쪽 바뀜은 On 문서 [커밋 기록](https://github.com/on-munseo/on-munseo.github.io/commits/main)에도 남깁니다.
Newest first (dates in Korea time). Server-side changes are also recorded in the On 문서 [commit history](https://github.com/on-munseo/on-munseo.github.io/commits/main).

- **2026-11-28 · 0.3.2 묶음** — 시범판·내 PC 판 엔진 2.2.4(2.2.3 + 쪽 나눔 고침 다섯). `on_fill`(`replace`·`cells` 포함)은 .hwp 서식을 채운 뒤 다시 읽은 글이 맞으면 HWPX 와 .hwp 를 함께 반환(`as` 기본 `both`, `as: "hwpx"` 면 HWPX 만), 맞추지 못하면 HWPX 만 반환하고 까닭을 적음. 법령 서식 80개 중 채울 칸 있는 48개 모두 .hwp 반환·다시 읽은 글 일치. npm 최신은 아직 0.3.1 이므로 설치·판 고정·지문은 그대로 유지.
  Trial and local engine 2.2.4 (2.2.3 plus five page-break fixes). For .hwp forms, `on_fill` (including `replace` and `cells`) returns HWPX and .hwp when text read back matches the filled text (`as` defaults to `both`; `as: "hwpx"` returns HWPX only); otherwise it returns HWPX only with the reason. All 48 fillable forms out of 80 statutory forms returned .hwp with matching text. npm latest is still 0.3.1, so installation pins and fingerprints are unchanged.

- **2026-11-26** · 처음 판 — 연결 안내(한국어·영어), 도구 8개 표(손님 도구 3개는 운영 서버에 손님으로 불러 확인), 직접 잰 성능, Claude Code 플러그인 설정, 공식 MCP 목록 꼴 `server.json`.
  First version — setup guide (Korean and English), table of the 8 tools (the 3 guest tools checked against the live server as a guest), measured results, Claude Code plugin files, and a `server.json` in the official MCP Registry format.

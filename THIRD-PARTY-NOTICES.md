# 함께 배포하는 공개 소스

각 항목의 라이선스 전문은 실행본 안의 해당 폴더에 그대로 들어 있음.

| 이름 | 버전 | 라이선스 | 쓰는 곳 | 전문 위치 |
|---|---|---|---|---|
| kordoc | 4.26.24 | MIT (일부 Apache-2.0 파생 코드 포함) | 한글·오피스·PDF 본문 추출 | `extract/node_modules/kordoc/LICENSE`, `NOTICE`, `THIRD_PARTY/` |
| kordoc이 쓰는 npm 패키지 | `src/Topa.Extract/package-lock.json`에 고정 | 각 패키지 참고 | 본문 추출 | `extract/node_modules/*/LICENSE*` |
| cfb (SheetJS) | 1.2.2 | Apache-2.0 | 옛 워드(.doc) 파일 열기 | `extract/node_modules/cfb/LICENSE` |
| iconv-lite | 0.7.3 | MIT | 옛 문서의 글자 풀기 | `extract/node_modules/iconv-lite/LICENSE` |
| Node.js | 실행본을 만든 PC의 버전 | MIT 등 | 본문 추출 프로세스 실행 | `licenses/Node.js-LICENSE.txt` |
| 나눔스퀘어라운드 OTF (NAVER Corporation) | - | SIL OFL 1.1 | 화면 글꼴 | `licenses/NanumSquareRound-LICENSE.txt` |
| Microsoft.Data.Sqlite, SQLitePCLRaw | 10.0.16 | MIT, Apache-2.0 | 색인 저장 | NuGet 패키지 |
| SQLite | - | 퍼블릭 도메인 | 색인 저장 | - |
| CommunityToolkit.Mvvm | 8.4.2 | MIT | 화면 모델 | NuGet 패키지 |
| .NET, WPF | 10 | MIT | 실행 환경 | https://github.com/dotnet/wpf/blob/main/LICENSE.TXT |

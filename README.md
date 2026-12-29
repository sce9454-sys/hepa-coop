# 헤파 홈페이지 Vercel 업로드 안내

기존 홈페이지를 수정하지 않고 만든 소개용 복사본입니다.
이사장 백은주, 소개, 사업, 교육·문화, 공개자료 안내, 국세청·홈택스 링크를 포함합니다.
후원 상담과 최신 공개자료는 기존 홈페이지로 연결합니다. 개인정보를 접수·저장하지 않습니다.
원본: https://hepa-coop.nutmegbrass2.chatgpt.site/
준비일: 2026-12-29. 공개 API 확인 당시 활용실적 게시물은 0건입니다.

## 공개 순서
1. 조합이 관리할 이메일로 GitHub 계정을 만듭니다. 비밀번호는 채팅에 보내지 마세요.
2. 새 저장소 이름을 hepa-homepage로 만듭니다.
3. ZIP을 압축 해제하고 public 폴더와 vercel.json, README.md를 저장소 최상위에 올립니다. ZIP 자체를 업로드하지 마세요.
4. Vercel에서 GitHub로 가입하고 해당 저장소만 연결합니다.
5. Add New → Project → hepa-homepage → Import.
6. Framework Preset은 Other, Root Directory는 저장소 최상위, Build Command는 빌드 없음, Output Directory는 public입니다. vercel.json에 출력 경로를 설정했습니다.
7. Deploy를 누르고 제공된 vercel.app 주소를 확인합니다.
8. 로그아웃한 브라우저에서도 접근 가능한지, 모바일 화면과 외부 링크를 확인합니다. 로그인을 요구하면 Deployment Protection 설정을 확인합니다.

## 기존 홈페이지와 검색
현재는 검토용 복사본이므로 noindex로 설정했습니다. canonical과 조직 URL도 기존 홈페이지를 가리킵니다.
기존 홈페이지는 변경하지 않았으며 GitHub와 자동 동기화하지 않습니다.
새 사이트를 정식 대표 홈페이지로 정하기 전까지 현재 설정을 유지하세요.
대표 주소를 바꿀 때는 noindex를 index로 변경하고 canonical, og:url, JSON-LD URL을 실제 새 주소로 함께 수정한 다음 새 주소로 사이트맵·네이버 소유확인을 준비합니다.
기존 네이버 소유확인 코드는 새 사이트에서 제거했습니다. 새 주소에는 새 확인값이 필요합니다.

## 활용실적 갱신
현재 안내 문구와 기존 홈페이지 최신자료 링크가 있습니다. 자동으로 자료를 복제하지 않습니다.
보고서가 확정되면 public/reports/ 폴더에 개인정보를 제거한 PDF를 올리고 public/index.html의 disclosure 구역에 제목·연도·모금액·활용액과 PDF 링크를 추가하세요.
실적이 없는 것을 임의로 0원 실적으로 작성하지 마세요.

## 요금
Vercel Hobby 이용은 개인·비상업적 사용 조건 및 사용량 제한에 따릅니다.
고유번호증 유무만으로 무료 적용이 확정되지 않습니다. 유료 플랜·부가서비스는 별도 선택하지 마세요.

# 기도 기록 (PrayLog) 개인정보처리방침

**기도 기록 (PrayLog)** (`com.praylog.app`, 이하 "앱")은 사용자의 개인정보를 소중히 보호하며, 「개인정보 보호법」 및 Google Play 정책을 준수합니다.

- **시행일**: 2026년 12월 30일
- **개발자 / 문의**: 이재우 (`jaewoo76@gmail.com`)

---

## 1. 수집 및 처리하는 정보

앱은 별도의 자체 백엔드 서버를 운영하지 않으며, 사용자가 입력한 데이터는 원칙적으로 **사용자의 기기 내부**에 저장됩니다.

1. **사용자 프로필 및 활동 기록 (기기 내 로컬 저장)**
   - **이름, 세례명, 협조단원돌봄 명단**: 주간 활동보고서 작성 및 Google 스프레드시트 대상자 열(`이름(첫글자)+세례명`) 매칭을 위해 사용됩니다.
   - **일일 활동 기록 및 활동 항목 설정**: 매일 기록한 활동 횟수와 사용자 지정 활동 항목을 기기 내부 저장소(`pray_log_data.json`)에 보관합니다.
2. **Google 계정 및 OAuth 2.0 인증 정보 (선택적 연동 시)**
   - 사용자가 `동기화`, `클라우드저장`, `주간집계 열기`, `엑셀 다운로드` 기능을 사용할 때 Google OAuth 2.0 웹 로그인을 통해 **Google 이메일 주소, 표시 이름, OAuth 액세스/리프레시 토큰**을 기기 내부(`SharedPreferences`)에 저장해 세션을 유지합니다.

---

## 2. Google API (Sheets / Drive) 사용 목적

앱이 요청하는 Google 권한(`spreadsheets`, `drive`, `userinfo.email`, `userinfo.profile`)은 아래 목적에 한해 사용됩니다.

- **템플릿 시트 동기화**: 사용자가 지정한 템플릿 Google 스프레드시트의 종목 및 활동내역을 읽기 전용으로 가져옵니다.
- **주간 집계 클라우드 저장**: 사용자가 지정한 Google Drive 폴더에 주간 집계 스프레드시트(`YYYYMMDD_상아탑Pr_활동사항_주간집계표`)를 생성·업데이트합니다.
- **주간 집계 열기 및 엑셀 다운로드**: 생성된 주간 집계 스프레드시트를 브라우저로 열거나 `.xlsx` 파일로 변환해 기기 다운로드 폴더에 저장합니다.

앱은 사용자의 Google Drive 내 다른 파일을 임의로 열람·수집하거나 제3자에게 전송하지 않습니다.

---

## 3. 제3자 제공 및 광고·추적 도구

- 앱은 수집된 정보를 제3자에게 판매, 공유 또는 제공하지 않습니다.
- 광고 SDK 또는 외부 행동 추적/분석 도구를 사용하지 않습니다.

---

## 4. 개인정보 보유 및 파기

- **기기 내 기록 삭제**: 앱 내 `내 정보 → 전체 기록 초기화`를 통해 모든 활동 기록을 즉시 삭제할 수 있습니다.
- **Google 연동 해제**: `내 정보 → 로그아웃`을 통해 저장된 Google OAuth 토큰 및 계정 세션을 즉시 삭제할 수 있습니다.
- **앱 삭제**: 앱을 기기에서 삭제하면 기기 내부에 저장된 모든 로컬 데이터 및 토큰이 영구적으로 삭제됩니다.

---

## 5. 개인정보처리방침 변경 및 문의

본 개인정보처리방침이 변경되는 경우 이 페이지를 통해 공지합니다. 문의사항은 아래 이메일로 연락해 주시기 바랍니다.

- **이메일**: `jaewoo76@gmail.com`

---

## Privacy Policy (English Summary)

**PrayLog (`com.praylog.app`)** stores user profile details (name, baptismal name, auxiliary members) and daily activity logs locally on the user's device. Optional Google Sign-In (OAuth 2.0 PKCE) is used solely to sync activity templates from Google Sheets and save/export weekly reports to the user's designated Google Drive folder. No personal data is collected on external developer servers, sold, or shared with third parties. Users can delete local records, sign out to revoke local OAuth tokens, or uninstall the app at any time. Contact: `jaewoo76@gmail.com`.

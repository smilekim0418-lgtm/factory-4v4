# Factory 4v4 Tactical — 설치 및 온라인 멀티플레이어 가이드

## 1. 설치 방법 (친구에게 배포할 때)
1. `Windows` 폴더 전체(또는 압축된 `.zip`)를 전달합니다.
2. 압축을 푼 뒤 **`Install_Factory4v4.bat`**을 더블 클릭합니다.
   - 기본 경로(`%LOCALAPPDATA%\Programs\Factory4v4Tactical`)에 자동 설치되고 **바탕화면 & 시작 메뉴 바로가기 + 제거 프로그램**이 생성됩니다.
   - *(설치 없이 바로 실행하려면 `FactoryEnvironmentCollect.exe`를 그대로 더블 클릭해도 됩니다!)*

---

## 2. 온라인 멀티플레이어 접속 방법 (서버비 0원)

### A. 같은 공유기/방(LAN)에서 플레이
1. **호스트:** 메인 메뉴 → **`HOST ONLINE MATCH`** → 방 이름·목표 점수(100/150/200) 선택 → **`LAUNCH ONLINE SERVER`** 클릭.
2. **참가자:** 메인 메뉴 → **`JOIN ONLINE (LAN / IP)`** → **`REFRESH LAN`** 클릭 → 목록에 뜬 방을 클릭하면 바로 입장!

### B. 멀리 있는 친구와 인터넷으로 플레이 (추천: Tailscale 무료 가상 LAN)
1. 호스트와 친구들이 무료 **[Tailscale](https://tailscale.com/)** 설치 후 같은 네트워크에 연결합니다. (포트포워딩 불필요!)
2. **호스트:** **`HOST ONLINE MATCH`** 클릭 후 화면에 표시되는 본인 IP(또는 Tailscale `100.x.x.x` IP)를 친구에게 알려줍니다.
3. **참가자:** **`JOIN ONLINE (LAN / IP)`** → 상단 IP 입력란에 호스트 IP 입력 → **`CONNECT IP`** 클릭! (UDP 포트 `7777` 자동 사용)
   - *(Tailscale 없이 공유기 포트포워딩으로 할 경우, 공유기 설정에서 **UDP 7777**을 호스트 PC로 열어주고 공인 IP로 접속하면 됩니다.)*

### C. 추후 Steam / Epic EOS 온라인 로비 확장 방법
- 모든 세션 생성/검색/참가는 이미 언리얼 표준 `IOnlineSubsystem` / `IOnlineSession` 인터페이스로 구현되어 있습니다.
- 추후 Steam AppID 또는 Epic EOS 계정을 연동할 때는 `Config/DefaultEngine.ini`의 `DefaultPlatformService=Null`을 `Steam` 또는 `EOS`로 바꾸고 해당 플러그인만 켜면 코드 수정 없이 확장됩니다.

---

## 3. 조작 키
- **이동 / 점프 / 질주:** `WASD` / `Space` / `Shift`
- **사격 / 1인칭 홀로사이트·4배율 스코프 정조준 / 재장전:** `좌클릭` / `우클릭` / `R` (`V`로 1인칭/3인칭 정조준 토글)
- **4종 무기 교체:** `1` AK-105 · `2` 샷건 · `3` SV-98 저격총 · `4` 권총 (또는 마우스 휠)
- **수류탄:** `G` 홀드(바운스 & 폭발 반경 프리뷰) → 떼면 투척 / `G + 우클릭` 언더핸드 숏 토스
- **전적표 / 메뉴·설정 / 문 열기:** `Tab` / `ESC` (에디터 테스트 중엔 `M`) / `F`

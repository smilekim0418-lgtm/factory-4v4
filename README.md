# 팩토리 4v4 (Factory 4v4 Tactical v2.0)

언리얼 엔진 기반 Windows 패키징 빌드(`Factory4v4_v2.0`) 배포 저장소입니다.  
실행 파일과 대용량 에셋(`.ucas` 631 MB, `.exe` 160 MB)은 Git 용량 제한(100 MiB)으로 인해 **GitHub Releases (`v2.0`)** 에 첨부되어 있습니다.

## 다운로드 및 실행
1. 우측 **[Releases → v2.0](../../releases/tag/v2.0)** 에서 `Factory4v4_v2.0_Windows.zip` (약 756 MB) 다운로드
2. ZIP 파일의 압축을 모두 해제
3. 아래 중 하나를 실행:
   - **정식 설치:** `Factory4v4_Setup.exe` (또는 `Install_Factory4v4.bat`)
   - **무설치 바로 실행:** `FactoryEnvironmentCollect.exe`
   - **저사양/내장그래픽 노트북(DX11):** `실습실_저사양_실행(DX11).bat`

## 주요 기능 (v2.0)
- 순수 C99 외부 탄도 물리 엔진(`FactoryBallisticsCore.c`) 탑재
  - `[1]` AK-105 돌격소총 · `[2]` M870 샷건 · `[3]` SV-98 저격총(4배율 스코프) · `[4]` 전술 권총
- GASP 파쿠르 기동: `[Shift+C]` 슬라이딩 · `[C/Ctrl]` 앉기 · `[Space]` 엄폐물 넘기
- `[G]` 수류탄 포물선 궤적·바운스·폭발 반경 미리보기 / `[G+우클릭]` 언더핸드
- 무료 LAN / IP 온라인 멀티플레이어 (UDP `7777`, Tailscale 권장)

## 포함된 문서
- [ONLINE_MULTIPLAYER_GUIDE.md](./ONLINE_MULTIPLAYER_GUIDE.md) — 설치, LAN/Tailscale 멀티플레이어 접속, 조작 키
- [INSTALL_GUIDE_KR.txt](./INSTALL_GUIDE_KR.txt) — 설치 및 주요 기능 요약
- [NOTICES.txt](./NOTICES.txt) — 서드파티 고지사항

> **참고:** 현재 저장소는 **비공개(Private)** 로 생성되어 있습니다. 공개(Public) 배포 전에는 포함된 `MalgunGothic.ttf` / `MalgunGothicBold.ttf` 폰트(Microsoft 저작권)의 라이선스를 확인하거나 오픈소스 한글 폰트(Noto Sans KR, Pretendard 등)로 교체하는 것을 권장합니다.

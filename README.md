# OmniLab

OmniLab은 Windows에서 실행하는 3D 가상 과학 실험실입니다.\
실험실을 걸어 다니며 기구를 조작하고, 변인을 바꿔 측정값과 그래프를 비교할 수 있습니다.\
가이드 실험을 따라가거나 자유 실험 작업대에서 기구와 시약을 조합해 볼 수 있습니다.

> **v4 실험실 완성(핵심 깊이 90.3 %, 독립 감사 기준)** — 중·고등 교육과정 핵심 현상 414개 중 374개(90.3 %)가 3D로 움직이는 장면(L2)이나 실물 장비 조합(L3)으로 보입니다. v4.0.0의 자체 판정(375개, 90.6 %)은 독립 감사에서 23개가 내려가 87.7 %로 고쳤고, v4.1.0에서 그 23개를 다시 만들어 화면 두 시점 비교로 확인된 것만 올렸습니다.

## 스크린샷

| 로비 | 역학실 단진자(측정 그래프) | 지구과학실 계절 변화(지구본 낮·밤) |
| --- | --- | --- |
| ![로비](docs/images/lobby.jpg) | ![단진자](docs/images/pendulum.jpg) | ![계절의 변화](docs/images/seasons.jpg) |

## 다운로드

**최신 릴리스: [v4.1.0 다운로드](https://github.com/XKV7/OmniLab-release/releases/tag/v4.1.0)**

1. 위 링크(또는 이 저장소의 **Releases**)에서 **v4.1.0** 릴리스를 엽니다.
2. **Assets**에서 둘 중 하나를 받습니다.
   - 설치형 `OmniLab-4.1.0-win-x64-setup.exe`(약 80 MB)
   - 포터블 `OmniLab-4.1.0-win-x64-portable.zip`(약 103 MB)
3. 실행하기 전에 PowerShell에서 `Get-FileHash -Algorithm SHA256 <받은 파일 경로>`를 실행합니다. 결과가 릴리스 노트의 SHA-256 값과 같은지 확인합니다.

[v4.1.0 릴리스 노트](RELEASE_NOTES_v4.1.md) · [v4.0.0 릴리스 노트](RELEASE_NOTES_v4.0.md) · [v3.3.0 릴리스 노트](RELEASE_NOTES_v3.3.md) · [v3.2.0 릴리스 노트](RELEASE_NOTES_v3.2.md) · [v3.1.0 릴리스 노트](RELEASE_NOTES_v3.1.md) · [v3.0.0 릴리스 노트](RELEASE_NOTES_v3.0.md) · [v1.9.0 릴리스 노트](RELEASE_NOTES_v1.9.md) · [v1.8.0 릴리스 노트](RELEASE_NOTES_v1.8.md) · [v1.7.0 릴리스 노트](RELEASE_NOTES_v1.7.md) · [v1.6.0 릴리스 노트](RELEASE_NOTES_v1.6.md) · [v1.5.0 릴리스 노트](RELEASE_NOTES_v1.5.md) · [v1.4.0 릴리스 노트](RELEASE_NOTES_v1.4.md) · [v1.3.0 릴리스 노트](RELEASE_NOTES_v1.3.md) · [v1.2.0 릴리스 노트](RELEASE_NOTES_v1.2.md) · [v1.1.0 릴리스 노트](RELEASE_NOTES_v1.1.md) · [v1.0 릴리스 노트](RELEASE_NOTES_v1.0.md)

## 실험의 깊이(독립 감사 기준)

현상 지도 728개를 아래 기준으로 판정했습니다. 승급은 1280×720 화면 두 시점 비교로 확인한 것만 했고, 10-G 승급 142건은 별도 독립 감사로 다시 판정했습니다(공유 애니메이션·숫자나 막대만 바뀌는 장면·가상 부품 조합은 강등). v4.1.0에서 강등된 23개를 다시 만들었습니다.

| 깊이 | 뜻 | 전체 728개 | 핵심 범위 414개 |
| --- | --- | ---: | ---: |
| L3 실물 조합 | 실제 장비·시약·시료를 작업대에서 조립하면 현상 자체가 3D로 보임 | 261 (35.9 %) | 224 (54.1 %) |
| L2 3D 시뮬레이션 | 그 현상만의 3D 장면이 계산에 따라 움직임 | 179 (24.6 %) | 150 (36.2 %) |
| L1 계산기 | 공통 계측대 숫자·표·그래프 | 288 (39.6 %) | 40 (9.7 %) |

핵심 범위(중·고등 교육과정)는 L2+L3가 **90.3 %**(독립 감사 기준)입니다. 감사에서 내려간 23개 중 12개는 실제 실험실 장비 조합(L3)으로, 10개는 현상 고유의 3D 장면(L2)으로 다시 확인했고 1개(계수 창 통계)는 L1로 남겼습니다. 남은 L1 40개는 3D로 직접 볼 현상이 없거나(전자 배치, 상대론 효과, 핵 결합 에너지 등) 표·스펙트럼이 핵심인 것입니다. 확장 범위(대학 기초·일상·공학 314개)는 아직 대부분 L1입니다.

## 최소 사양

| 항목 | 사양 |
| --- | --- |
| 운영체제 | Windows 10 또는 11, 64비트 |
| 그래픽 | DirectX 11 지원 |
| 메모리 | RAM 8GB 권장 |

## 설치 방법

1. 다운로드한 `*-setup.exe`를 엽니다.
2. **Windows의 PC 보호** 창이 뜨면 공식 GitHub 릴리스에서 받은 파일인지 먼저 확인합니다. 학교나 기관 PC에서는 관리자에게 설치 승인을 받습니다. 출처나 파일을 확인할 수 없으면 창을 닫습니다.
3. 공식 파일을 확인했고 설치가 허용되어 있으면 **추가 정보 → 실행**을 선택합니다. 기관 정책으로 실행이 제한되면 관리자에게 문의합니다.
4. 설치 마법사에서 설치 위치를 선택하고 설치를 완료합니다.
5. 시작 메뉴에서 **OmniLab**을 실행합니다.

[Microsoft Defender SmartScreen 안내](https://learn.microsoft.com/ko-kr/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)

### 포터블 버전

1. `*-portable.zip`을 마우스 오른쪽 버튼으로 클릭해 **모두 압축 풀기**를 선택합니다.
2. 압축을 푼 폴더에서 **OmniLab 실행.bat**을 엽니다. 실행 파일과 함께 풀린 데이터 폴더는 같은 위치에 둡니다.
3. 그래픽이 깨지거나 실행이 느리면 같은 폴더에서 **OmniLab 안전 모드로 실행.bat**을 엽니다.

### 안전 모드 바로가기

설치형은 시작 메뉴와 바탕화면에 **OmniLab (안전 모드)** 바로가기를 만듭니다. 그래픽 품질을 **최저**로 적용하고 1280×720 창으로 실행합니다. 안전 모드에서 적용한 최저 품질은 설정에 저장되지 않습니다.

## 조작키

| 조작 | 동작 |
| --- | --- |
| W / A / S / D | 앞 / 왼쪽 / 뒤 / 오른쪽 이동 |
| 마우스 | 시점 돌리기 |
| E | 조준한 실험대·문·게시판·기구 사용 또는 실험대에서 나오기 |
| I 또는 Tab | 인벤토리(장비·시약 꺼내기, v1.1.0) |
| 1 ~ 9 | 핫바 칸 고르기 → 상판 클릭으로 놓기 |
| F / F 길게 | 가리킨 장비의 기본 동작 / 원형 메뉴 |
| Q | 가리킨 장비의 연결 풀기 |
| Ctrl+Z / Ctrl+Y | 작업대 되돌리기 / 다시 하기 |
| 도구함을 바라보고 E | 자유 실험 작업대의 도구함 탭을 열어 장비 선택 |
| F3 | 성능 표시 전환(한 줄 → 자세히 → 끔) |
| F5 | 투어에서 현재 실험을 처음 상태로 되돌리고 자동 조작 정지 |
| F6 | 현재 투어 지점 다시 시작 |
| F7 / F8 | 이전 / 다음 투어 지점 |
| F9 | 투어 자동 재생 / 발표자 조작 전환 |
| Esc | 투어 종료 또는 일반 플레이에서 일시정지 |

## 실험실

- 역학실
- 전기·자기실
- 빛·소리실
- 지구과학실
- 화학실
- 생물실
- 현대 물리실
- 지구·우주실

로비의 **실험 찾기 · 현상 지도** 게시판에서 이름이나 현상으로 실험을 찾을 수 있습니다. 야외 해안 마을에서는 관측 장비를 사용할 수 있습니다.

## 크레딧과 라이선스

- 실험실 일부 텍스처와 HDRI는 Poly Haven 및 ambientCG, 일부 효과음은 Freesound와 Kenney에서 가져왔으며 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)을 따릅니다.
- 지구 낮 지도 **Blue Marble Next Generation**의 출처는 NASA Earth Observatory, Reto Stöckli(NASA Goddard Space Flight Center)입니다. 미국 퍼블릭 도메인 자료를 2048×1024로 축소해 사용했습니다. [NASA 원본](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-map/)
- 지구 밤 지도(도시 불빛) **Black Marble 2016 Color**의 출처는 NASA Earth Observatory(Suomi NPP VIIRS 자료)입니다. 미국 퍼블릭 도메인 자료를 2048×1024로 축소해 지구본의 밤 쪽에 사용했습니다. [NASA 원본](https://science.nasa.gov/earth/earth-observatory/earth-at-night/maps/)
- 별 목록은 **HYG Database v4.1**, **David Nash / Astronexus**의 자료를 사용합니다. 태양을 제외하고 시등급 3 이하인 별 179개의 이름·별자리·J2000 적경·적위·등급을 추려 앱의 별 목록으로 변환했습니다. 파생 목록에도 CC BY-SA 4.0을 적용합니다. [HYG 원본](https://github.com/astronexus/HYG-Database/tree/main/hyg/CURRENT) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Noto Sans KR, Noto Sans Math, Noto Sans는 SIL Open Font License 1.1을 따릅니다. 세부 출처와 구성 요소별 고지는 앱의 크레딧 화면과 배포본의 `Licenses` 폴더에 있습니다.

### 라이선스·출처 전체 문서

- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): 그래픽·효과음·글꼴·Unity 패키지 등 제3자 구성 요소의 저작자·라이선스·고지입니다.
- [DATA_SOURCES.md](DATA_SOURCES.md): 물성·반응·천문 등 과학 자료의 출처와 엔진별 검증 기준입니다.
- [LICENSES](LICENSES/): 라이선스 원문입니다(OFL 1.1, CC BY-SA 4.0, Apache 2.0, Unity 패키지 고지 등).
- 앱에서는 **메뉴 → 크레딧 → 라이선스·출처** 탭에서 볼 수 있습니다. v1.2.0부터는 설치 폴더와 포터블 폴더에도 같은 문서가 들어갑니다.

이 저장소에는 배포 문서와 스크린샷만 있습니다. 앱 실행 파일은 릴리스 Assets로만 배포합니다.

## 문의

이 GitHub 저장소의 **Issues**에 오류나 개선 의견을 남겨 주세요. 앱 버전, Windows 버전, 문제가 발생한 실험과 재현 순서를 적어 주시면 확인에 도움이 됩니다.

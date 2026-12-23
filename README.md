# 3d-devTools

ENOVIA(3DEXPERIENCE) 개발용 도구 배포 파일입니다. 파일명은 고정이며 항상 최신 버전입니다.

| 도구 | 버전 | 다운로드 | 설명 |
| --- | --- | --- | --- |
| 3D Inspector | 0.22.16 | [3d-inspector.zip](https://github.com/LeeOuHyoun/3d-devTools/raw/main/3d-inspector.zip) | 위젯 화면에 로드된 소스를 검색하는 크롬 개발자도구 확장 |
| 3D MQL Console | 0.0.157 | [3d-mql-console.vsix](https://github.com/LeeOuHyoun/3d-devTools/raw/main/3d-mql-console.vsix) | ENOVIA MQL 세션을 편집기 탭에서 사용하는 VS Code 확장 |
| 3D MQL Graph | 0.0.236 | [3d-mql-graph.vsix](https://github.com/LeeOuHyoun/3d-devTools/raw/main/3d-mql-graph.vsix) | ENOVIA MQL로 객체와 관계를 그래프로 탐색하는 VS Code 확장 |
| 3D MQL Navigator | 0.0.287 | [설치 파일](https://github.com/LeeOuHyoun/3d-devTools/raw/main/3d-mql-navigator-setup.exe) · [실행 파일](https://github.com/LeeOuHyoun/3d-devTools/raw/main/3d-mql-navigator.exe) | 3D MQL Graph·Console을 VS Code 없이 쓰는 Windows 데스크톱 앱 |

## 3D Inspector 설치

1. zip을 고정된 위치(예: `C:\tools\3d-inspector`)에 압축을 풉니다.
2. 크롬에서 `chrome://extensions`를 열고 오른쪽 위 **개발자 모드**를 켭니다.
3. **압축해제된 확장 프로그램을 로드합니다**를 누르고 압축을 푼 폴더를 선택합니다.
4. 3DEXPERIENCE 페이지를 새로고침합니다.

업데이트할 때는 새 zip을 같은 폴더에 덮어 풀고 `chrome://extensions`에서 새로고침 버튼을 누릅니다.

## 3D MQL Console / 3D MQL Graph 설치

VS Code 확장 보기(`Ctrl+Shift+X`) 오른쪽 위 `...` → **VSIX에서 설치...** 로 vsix 파일을 선택합니다.

또는 터미널에서 설치합니다.

```
code --install-extension 3d-mql-console.vsix
code --install-extension 3d-mql-graph.vsix
```

업데이트할 때도 같은 방법으로 새 vsix를 설치합니다.

## 3D MQL Navigator 설치

둘 중 하나를 고릅니다. 설정은 두 방식이 같은 곳(`%LOCALAPPDATA%\com.rulensys.mql-navigator`)에 저장하므로 바꿔 써도 유지됩니다.

- **설치 파일** `3d-mql-navigator-setup.exe`: 실행하면 시작 메뉴에 등록됩니다. 업데이트할 때는 지우지 않고 새 설치 파일을 그대로 실행합니다.
- **실행 파일** `3d-mql-navigator.exe`: 설치 없이 바로 실행합니다. 업데이트할 때는 새 파일로 덮어씁니다.

`mql`이 PATH에 있어야 합니다. 없으면 오른쪽 위 설정(톱니)의 환경 변수에 `PATH=...`를 넣습니다. 코드 서명이 없어 처음 실행할 때 Windows 경고가 뜨면 **추가 정보 → 실행**을 누릅니다.

경고 없이 바로 실행하려면 받은 파일의 다운로드 표시를 지웁니다. 새 버전을 받아 덮어쓰면 다시 지웁니다.

```
Unblock-File "C:\경로\3d-mql-navigator.exe"
```

또는 파일 우클릭 → **속성** → 아래쪽 **차단 해제**를 체크합니다. 회사 보안 정책에 따라 막힐 수 있으며, 그때는 VS Code 확장을 씁니다.

## 3D MQL Navigator 배경 테마

`themes` 폴더의 `.mqltheme` 파일은 Navigator 빈 화면 배경입니다. 설치 파일과 따로 받습니다.

| 파일 | 내용 |
| --- | --- |
| [space-milkyway.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/space-milkyway.mqltheme) | 은하수 (다크 전용) |
| [space-starchart.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/space-starchart.mqltheme) | 별자리 (다크 전용) |
| [space-startrails.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/space-startrails.mqltheme) | 별 궤적 (다크 전용) |
| [bom-nebula.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/bom-nebula.mqltheme) | 우주 · BOM 성운 (가스 구름 속 BOM 별자리, 마우스를 멈추면 최상위까지 경로가 빛남) |
| [bom-galaxy.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/bom-galaxy.mqltheme) | 우주 · BOM 은하 (다크 전용, 나선 은하, 별에 마우스를 멈추면 중심까지 길이 빛남) |
| [digital-rain.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/digital-rain.mqltheme) | 디지털 · 코드 비 (가타카나와 숫자가 위에서 떨어지고 마우스를 움직이면 새 줄기가 생김) |
| [draft-blueprint.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/draft-blueprint.mqltheme) | 제도 · 청사진 |
| [sky-aurora.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/sky-aurora.mqltheme) | 하늘 · 오로라 |
| [ink-mountains.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/ink-mountains.mqltheme) | 수묵 · 산수 |
| [sky-hours.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/sky-hours.mqltheme) | 하늘 · 시간 (실제 시각에 맞춰 바뀜) |
| [map-contour.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/map-contour.mqltheme) | 지도 · 등고선 |
| [draft-circuit.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/draft-circuit.mqltheme) | 제도 · 회로 기판 |
| [sea-deep.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/sea-deep.mqltheme) | 바다 · 심해 |
| [pond-koi.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/pond-koi.mqltheme) | 연못 · 잉어 |
| [night-fireflies.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/night-fireflies.mqltheme) | 여름밤 · 반딧불이 (다크 전용) |
| [night-city.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/night-city.mqltheme) | 도시 · 야경 (다크 전용) |
| [castle-sakura.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/castle-sakura.mqltheme) | 봄 · 성과 벚꽃 |
| [sakura-canal.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/sakura-canal.mqltheme) | 봄 · 벚꽃 수로 |
| [seaside-train.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/seaside-train.mqltheme) | 여름 · 바닷가 전철 |
| [wagasa-light.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/wagasa-light.mqltheme) | 축제 · 빛 우산 |
| [cat-shop.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/cat-shop.mqltheme) | 고양이 가게 |
| [memory-wall.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/memory-wall.mqltheme) | 추억 벽 |
| [paper-bamboo.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/paper-bamboo.mqltheme) | 창호 · 대나무 그림자 (라이트에 잘 어울림, 바람에 댓잎 그림자가 흔들림) |
| [pond-rain.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/pond-rain.mqltheme) | 연못 · 연잎과 비 (라이트에 잘 어울림, 빗방울 물결과 연잎 위 물방울) |
| [garden-sand.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/garden-sand.mqltheme) | 정원 · 모래 무늬 (라이트에 잘 어울림, 마우스가 지나간 자리에 갈퀴 자국) |
| [draft-pencil.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/draft-pencil.mqltheme) | 제도 · 연필 스케치 (라이트에 잘 어울림, 기계 부품이 연필로 그려졌다 지워짐) |
| [paper-cranes.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/paper-cranes.mqltheme) | 종이 · 종이학 (라이트에 잘 어울림, 줄에 꿴 종이학과 나는 종이학) |
| [pixel-canal.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/pixel-canal.mqltheme) | 도트 · 벚꽃 수로 (밤 가로등 빛 번짐과 물 반사, 떨어지는 꽃잎) |
| [pixel-workshop.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/pixel-workshop.mqltheme) | 도트 · 공방 (비스듬히 본 작은 공방에서 부품이 조립품이 되어 상자로) |
| [pixel-horizon.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/pixel-horizon.mqltheme) | 도트 · 지평선 (원근 도트 들판 위를 천천히 나는 장면) |
| [opus-score.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/opus-score.mqltheme) | 음악 · 작품번호 5.6 (비단처럼 흐르는 오선 위로 음표가 지나가고, 마우스가 줄을 스치면 현처럼 떨림) |
| [clock-movement.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/clock-movement.mqltheme) | 시계 · 무브먼트 (맞물려 도는 톱니바퀴와 실제 시각, 마우스를 따라 금속에 빛이 비침) |
| [gallery-mobile.mqltheme](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/gallery-mobile.mqltheme) | 갤러리 · 모빌 (균형 잡힌 모빌이 벽에 그림자를 드리우며 흔들리고, 마우스가 바람이 됨) |

미리 보기: [preview.html](https://github.com/LeeOuHyoun/3d-devTools/raw/main/themes/preview.html) 을 테마 파일과 같은 폴더에 받아 Edge 로 열고 **폴더 고르기** 로 그 폴더를 고르면, 테마 목록과 Graph · Console 화면 위 실제 모습을 볼 수 있습니다(다크 · 라이트, 다크 전용 표시, 계절 효과 봄 · 10월 · 11월 · 12월과 겹쳐 보기, 맨 위 **테마 없음** 은 테마를 끈 모습). 고른 폴더는 다음에 열 때 기억하고, 폴더에 파일을 더 받아 넣으면 목록에 바로 나타납니다.

직접 만들기: preview.html 의 **테마 만들기** 에서 AI 에게 줄 프롬프트를 복사해 원하는 모습을 적어 보내고, 받은 코드를 `영문-이름.js` 로 저장해 미리 보기 화면에 끌어다 놓으면 바로 보입니다(폴더에서는 `.mqltheme` 만 읽습니다). **성능 검사** 로 CPU 기준을 확인한 뒤 **.mqltheme 로 저장** 한 파일을 추가하면 됩니다.

설정(톱니) → **배경** → **추가…** 로 파일을 고릅니다. Navigator 0.0.192 부터 쓸 수 있고, 0.0.193 부터는 계절 효과와 함께 보입니다(테마는 뒤, 계절 효과는 앞). 이미 추가했다면 새 파일로 다시 **추가…** 하면 바뀝니다. 0.0.194 부터 여러 파일을 한 번에 고를 수 있습니다. 우주 테마 3종과 반딧불이 · 야경은 다크 테마에서만 보입니다. 0.0.247 부터 다크 전용 테마는 설정 목록 이름 뒤에 "(다크 전용)" 이 붙습니다(이 표시는 위 다섯 테마를 새 파일로 다시 추가해야 보입니다). 0.0.197 부터 테마가 Graph · Console 내용 뒤에 깔려 결과가 있어도 남습니다(이 동작은 새 테마 파일로 다시 추가해야 보입니다).

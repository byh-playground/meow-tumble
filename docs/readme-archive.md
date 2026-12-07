# 이전 README 기록

이 문서는 README 정리 이전의 기획·구현·버전·검증 기록을 보존하는 읽기 전용 이력입니다. 기록 당시의 내용이며 현행 요구사항이나 검증 통과의 근거가 아닙니다. [원문 스냅샷](https://github.com/byh-playground/meow-tumble/blob/50d177df8f464303d64a7933adbf4c391179a10f/README.md)에서 당시 상대 경로와 내용 전체를 확인할 수 있습니다. 현행 공개 안내는 [README](../README.md), 개발 기준은 [AGENTS](../AGENTS.md)를 따릅니다.

---

# 와르르냥 / Meow Tumble

## 소스 모듈과 프리뷰 배포

- `index.html`은 HTML 진입점이며 기존 인라인 코드 대신 `src/main.js`와 `src/styles/main.css`를 직접 읽습니다.
- 시각 공통 기능은 `src/visual/{math3d,geometry,house,renderer3d}.js`의 네이티브 ESM으로 분리했습니다. 초기화 순서·게임 규칙·저장·네트워크·GameKit/Rapier 고정 버전은 유지합니다.
- 게임 실행에는 Node/번들러 빌드가 필요하지 않으며, 정적 HTTPS 서버에서 루트 `index.html`을 엽니다. 특정 Git 태그를 프리뷰할 때에는 같은 태그의 `src/`도 함께 제공해야 합니다.
- Pages 워크플로는 정적 소스를 복사하고 문법/메타데이터를 확인할 뿐 게임 번들을 생성하지 않습니다. 최종 Pages 배포 소스를 브랜치 방식으로 전환하기 전까지 기존 Actions 업로드 계약은 유지합니다.
- 리팩터링 후 실기기·실제 WebRTC 2인·Rapier 장면 E2E는 별도 검증 범위입니다. 소스 분리를 검증 통과나 Stable 승격으로 취급하지 않습니다.

작은 고양이가 식탁 위 거대한 젠가탑을 연속으로 들이받아 **콤보로 성장**하고, 화가 난 사람이 집에 있는 물건(공·전동 쥐·로봇청소기)으로 방해하면 외곽 방의 거점을 부숴 끊는 **Rapier 3D 물리 게임**입니다. 블록이 무너지는 마지막 순간까지 관전하세요.

**[▶ 바로 플레이 / Play now](https://byh-playground.github.io/meow-tumble/)** · **v0.29.0** · PC / 터치 · 1–4명

![실제 Edge에서 실행한 와르르냥](../docs/gameplay.png)

A small cat chains headbutts into the Jenga tower for combo XP, dodges the increasingly angry people and their household gadgets, and topples the tower through real rigid-body physics. Watch the collapse unfold before the result screen.

## 조작

| 행동 | PC | 터치 |
| --- | --- | --- |
| 이동 / 시점 | WASD·방향키 / 마우스 이동 | 왼쪽 스틱 / 오른쪽 드래그 |
| 할퀴기 / 박치기 | F·좌클릭 짧게 / 길게 누른 뒤 놓기 | 발바닥 버튼 탭 / 홀드 |
| 점프 / 구르기 | Space 홀드 후 놓기 / Shift (지상·공중) | 점프 홀드 / 구르기 버튼 (지상·공중) |

시작하기 → 혼자 시작, 또는 친구와 함께 → 방 만들기·4자리 코드 참가 → 방장이 시작합니다. 도움말·설정은 별도 화면이며, 플레이 중 지도·상세 버튼으로 추가 HUD를 확인합니다. 결과 화면에서는 방장이 다시 시작하거나 각자 타이틀로 돌아갈 수 있습니다. 최고 레벨은 12이며 도달하면 MAX로 표시합니다. HP가 0이면 현재 레벨 구간 XP의 10%를 잃고 경계를 넘으면 레벨이 내려갑니다 (최저 1). 만렙에서는 11→12 구간을 기준으로 차감하고 초과 XP는 쌓이지 않습니다. 탑 진행도는 유지하며 부활합니다. Esc로 마우스 잠금을 해제합니다.

## 실행과 구성

`index.html` 하나가 현행 소스이자 배포 파일입니다. 빌드가 없습니다. 저장소에서 `python -m http.server 8080`을 실행한 뒤 http://localhost:8080 에 접속합니다. WebGL 및 외부 GameKit·Rapier CDN 접속이 필요합니다. 멀티플레이에는 공개 Nostr relay와 WebRTC 연결이 필요합니다.

GameKit **v0.41.3**의 source `bb3f59614c8d4da8188a3ffdc2eff43314fabe5f`, dist `c819a0b48fb650ee8222f7d5ea90a63a2b9306d1`, manifest SHA-256 `d9c141ee18be4ce7a33cc8c39bdba75d5cd76e0b8ecdf7c2038386bc75cd9851`에 고정합니다. `RoomSession`의 `profiles.lockstep`, 멤버십 어댑터, 방 capability가 SDK의 현재 공개 API와 맞는지 확인하고, 부팅 때 10개 모듈(save 포함)의 필수 named export를 검사합니다. 연결 중 취소는 즉시 정리하고, 승인된 참가자의 퇴장은 `RoomSession.leave()` 합의를 기다린 뒤 정리합니다. 입력·루프·PRNG·방/세션·보간·확정 표시 이벤트를 SDK가 맡고, 호스트의 Rapier 월드가 싱글/멀티의 같은 게임 규칙을 실행합니다. 게스트 보간은 표시 전용이며 별도 이동 시뮬레이션을 만들지 않습니다. 전체 모듈 해시는 [dependencies.json](../docs/dependencies.json)에 있습니다.

GameKit RoomSession의 wire protocol 3과 Room 계약 2는 v0.3.2에서도 같지만 세션 HELLO는 SDK library version을 검사합니다. 서로 다른 SDK 버전의 클라이언트는 함께 시작할 수 없으므로 게임 버전과 방 namespace를 올립니다. 현재 namespace는 **0.23.0**, 게임 패킷 protocol 21이며 Rapier 0.21.0은 유지합니다.

## 검증과 배포

Windows Edge와 실제 Rapier·GameKit, 서로 분리된 두 브라우저의 실제 Nostr/WebRTC 연결로 대표 흐름을 확인합니다. 이동·양쪽 경사로·구르기·방 참가·멀티 이동·재시작이 검증 대상입니다. HP 0와 붕괴는 실제 엔진을 사용하는 통제된 상태 경계 시나리오도 별도로 확인합니다. 초기 이관 기록은 [이관 PR #1](https://github.com/byh-playground/meow-tumble/pull/1), 현재 v0.19.0 / GameKit 0.14.3의 검증 결과와 한계는 [GameKit 업데이트 PR #28](https://github.com/byh-playground/meow-tumble/pull/28)에 기록합니다. 외부 NAT 간 연결, 4인, 모바일 실기기, 장시간 밸런스는 미검증입니다.

Actions는 원본 `index.html`을 변경 없이 Pages에 넣고, 같은 HTML의 SHA-256과 커밋·버전·SDK pin을 담은 `build.json`을 함께 게시합니다. 게임 실행에는 추가 빌드 산출물이나 런타임 의존성이 없습니다. 회귀 스크립트는 임시 검증 환경에서 실행하고 저장소에 남기지 않습니다.

## 출처와 관리

원본 `do_meow_no_house_raid_v0_9_3.html`의 크기·SHA-256·출처·최초 커밋은 [origin.json](../docs/origin.json)에 보존합니다. 원본 코드는 최초 커밋에서 볼 수 있으며 실행 복사본을 중복 유지하지 않습니다. 원본의 절차적 집·고양이 렌더, Rapier 물리, 조작과 붕괴 관전을 유지했습니다.

0.10.0은 원격 동작·전투 이벤트 패킷 변경으로 이전 방과 호환되지 않는 MINOR 변경입니다. 전역/캐릭터 부활 타이머 중복, 원격 HP 차이로 타격을 추정하던 경로, 별도 게스트 이동 예측, 재시작 시 물리 큐 누수를 정리했습니다.

[개발 규칙](https://github.com/byh-playground/bloom-reference/blob/main/rules/development.html) · [관리 규칙](https://github.com/byh-playground/bloom-reference/blob/main/rules/project-management.html) · [UI/UX 규칙](https://github.com/byh-playground/bloom-reference/blob/main/rules/visual-ux.html)

이 저장소에 새 프로젝트 라이선스를 임의로 부여하지 않았습니다. 외부 [Rapier 0.21.0](https://github.com/dimforge/rapier.js) 및 [Bloom GameKit](https://github.com/byh-playground/bloom-gamekit)의 기존 권리·고지를 유지합니다. 집·고양이·효과는 원본의 절차적 그래픽이며 별도 이미지 에셋으로 교체하지 않았습니다.

## GameKit 0.3.1 후보 검증

0.10.1은 SDK 배포 pin과 공식 모듈 해시만 갱신한 호환 PATCH입니다. 게임 규칙·30TPS·기존 방 namespace를 유지합니다. [현재 로컬 결과](../docs/verification-sdk031.json)는 Chromium 시작 단계의 실행 환경 차단이며 게임 PASS가 아닙니다. 기존 Edge 검증은 위에 별도 역사 기록으로 유지합니다. 사용자 요청에 따라 이번 호환 PATCH는 정적 코드·빌드 검증으로 배포하며, 실제 브라우저 재검증은 추후 사용자 확인으로 남깁니다.

## 메뉴 정리 0.10.2 (후보)

타이틀·모드 선택·대기실·도움말·설정을 GameKit navigation의 hash 화면으로 분리합니다. 주소 진입과 이력 복원은 게임 시작·방 종료를 실행하지 않습니다. 플레이 중 도움말·설정은 입력만 차단하며 세계는 계속 움직입니다. 기존 게임 규칙·네트워크 계약은 유지하는 호환 PATCH입니다. 실제 브라우저 검증 및 배포 상태는 해당 PR에 기록합니다.

## 성장 확장 0.10.3

1–8 레벨의 XP 문턱과 위력을 보존하고 최고 레벨을 12로 확장합니다. 새 누적 XP 문턱은 47/58/70/83이며 질량은 레벨당 ×1.5, 박치기 기본속도는 +5/7씩 기존 추세를 연장합니다. 사망 XP 손실은 소수 첫째 자리까지 적용되며 호스트의 한 번의 사망 전이에서만 차감합니다. 스냅샷 형식은 유지합니다. 실제 브라우저 검증과 배포 상태는 해당 PR에서 확인합니다.

고양이 외형·충돌 반지름은 기존 기본 크기 대비 LV1 60%에서 LV12 120%까지 선형 성장합니다. 레벨 하락도 같은 크기·질량 경로를 사용하며 발 위치를 유지합니다. 할퀴기 판정·그림자·전신 회전·이름표·카메라 주시 높이도 크기를 따릅니다.

## 로봇청소기 장애물 0.11.0

서쪽·동쪽 사냥 통로에 낮고 둥근 로봇청소기가 한 대씩 순찰합니다. 불빛·경고음과 바닥 방향 표시를 보고 옆으로 피하거나 구르세요. 1초 예고 뒤 방향을 바꾸지 않고 짧게 돌진하며, 실제 충돌 충격량에 비례한 피해와 Rapier가 계산한 밀침을 받습니다. 벽에 부딪히면 2.4초 멈추므로 그 틈에 사냥할 수 있습니다. 청소기는 XP를 빼앗거나 사냥 보상을 바꾸지 않습니다. 시작 직후 5초와 부활 무적 중에는 대상을 잡지 않으며 시작 구역을 보호합니다.

순찰·돌진 능력이 전용 상태와 설정을 소유하고 기존 Rapier 접촉·공통 HP 경로를 사용합니다. 호스트만 물리를 실행하며 게스트는 GameKit 보간과 확정 표시 이벤트로 청소기·경고음을 표시합니다. 새 청소기 스냅샷은 기존 방과 호환되지 않으므로 MINOR 0.11.0 및 전용 방 namespace를 사용합니다. GameKit·Rapier 의존성 및 기존 배포 경로는 유지합니다. 실제 브라우저 검증과 배포 상태는 해당 PR에서 확인합니다.


## 이동 표시와 벽 카메라 0.11.1

카메라·고양이·먹이·로봇청소기·월드 체력바가 GameKit PresentationRuntime의 같은 표시 프레임을 읽습니다. 싱글/호스트는 완료된 30 TPS 물리 표본과 공식 loop alpha를, 게스트는 수신한 표본을 사용합니다. 표시 좌표는 물리·HP·입력에 되쓰지 않으며 부활·재시작은 이전 경로와 연결하지 않습니다. 기존 게스트 전용 보간과 원본 좌표 fallback은 제거했습니다. 공식 loop가 긴 프레임 공백의 누적 시간이나 숨김 상태의 타이밍을 버릴 때에는 로컬 표시 구간도 현재 권위 표본으로 재설정합니다. 게스트 수신 시계와 일반 프레임의 보간 연속성은 유지합니다.

벽 카메라는 사용자가 정한 방향과 어깨 기준점을 유지합니다. Rapier 구체 스윕으로 반경과 여유를 포함한 안전거리를 구하고 GameKit camera의 CollisionBoom이 즉시 안쪽으로 줄인 뒤 잠시 유지하고 시간 기준으로 복원합니다. 옆·위쪽 후보로 카메라를 자동 전환하거나 최소 보기 거리를 이유로 벽을 통과하지 않습니다. 피격 흔들림의 최종 위치도 충돌을 다시 검사합니다.

설계 근거: [Unity Deoccluder의 Pull Camera Forward·Smoothing Time](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineDeoccluder.html), [Third Person Follow 충돌 감쇠](https://docs.unity3d.com/Packages/com.unity.cinemachine@3.1/manual/CinemachineThirdPersonFollow.html), [Unreal SpringArm의 구체 충돌 검사](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/USpringArmComponent), [Rapier 장면 쿼리](https://rapier.rs/docs/user_guides/javascript/scene_queries/). 실제 검증 범위·미검증 조건·배포 상태는 해당 PR에 기록합니다.

## 몹 모델과 조작 연계 0.12.0

쥐의 코·귀·눈·수염·마디 꼬리, 딱정벌레의 두 날개껍질·촉수·여섯 다리, 거미의 배·머리·여덟 관절 다리를 기존 절차적 메시로 구별합니다. 발과 꼬리는 같은 표시 프레임의 이동 속도·방향을 따르며 멀리 있는 몹은 세부 묘사를 줄입니다. 사람의 얼굴·옷과 둥근 청소기의 범퍼·센서·상판도 다듬었습니다. 충돌 반지름·HP·보상·기존 카메라와 고양이의 기본 외형은 유지합니다.

점프·낙하 중에도 기존 구르기를 사용합니다. 지상·공중이 1.35초 쿨다운과 650ms 행동·기존 무적 구간을 공유하며, 공중 구르기는 수직 속도에 충격을 주지 않습니다. 피격 행동불능은 유지합니다. 전신 회전 동안 귀·팔다리·꼬리가 말렸다가 펴지고 착지 후 180ms 동안 자세를 정리합니다. 모두 호스트의 같은 상태 전이와 게스트 표시 모델을 사용합니다.

GameKit ActionState의 press/release 보존 위에 게임이 소유하는 짧은 유예를 적용합니다: 점프 150ms, 발판을 벗어난 점프 유예 100ms, 구르기 쿨다운 경계 150ms, 발톱 쿨다운 경계 120ms. 점프 홀드 차징과 최고 초기 속도 20은 그대로이며 한 요청은 한 번만 실행합니다. 일찍 누른 요청이 만료되면 나중 착지·쿨다운 완료에서 실행하지 않습니다. 사망·재시작·메뉴·취소·긴 타이밍 공백에서 요청을 정리합니다. 터치 capture 실패 시에도 화면 밖 해제가 수집되며 취소는 공격/점프 release로 취급하지 않습니다.

멀티 입력의 남은 bit에 명시적 취소 edge를 추가해 게스트의 메뉴·입력 취소가 호스트 예약까지 비웁니다. 기존 입력/스냅샷 크기는 유지하지만 새 취소 계약 때문에 방 namespace와 제품 MINOR를 0.12.0으로 분리합니다. 구버전 방과 섞이지 않습니다. SDK·Rapier pin과 기존 main→Pages 배포는 유지합니다.

설계 참고: [BLOOM 시각 UX의 입력·예고·실행·회복 및 취소 계약](https://github.com/byh-playground/bloom-reference/blob/main/rules/visual-ux.html), [GameKit 입력 소유권](https://github.com/byh-playground/bloom-gamekit/blob/main/modules/input/README.md), [Celeste 개발자 공개 코드의 점프 유예](https://github.com/NoelFB/Celeste/blob/master/Source/Player/Player.cs). 외부 모델/이미지/코드를 복사하지 않았습니다. 실제 Edge PC·390px·RTC 검증 결과와 한계는 해당 PR에 기록합니다.

## 모바일 가로 플레이 0.12.1

터치 기기는 가로 화면 기준으로 HUD와 104px 이동 스틱, 64px 점프·60px 구르기·92px 공격 버튼을 배치합니다. 화면 안전 영역을 피하고 상세 HUD는 중앙의 스크롤 패널에서 확인합니다. 세로 진입에는 회전 안내를 제공하며 진행 중 회전에서는 눌린 입력과 입력 버퍼만 취소합니다. 본게임·멀티 시뮬레이션, 방 연결과 카메라 방향은 유지합니다. 캔버스를 CSS로 회전하지 않고 실제 뷰포트 비율로 투영합니다.

방향 잠금은 지원 브라우저에서 사용자가 가로 전환 버튼을 누를 때 전체 화면과 함께 시도합니다. API가 없거나 거절되면 수동 회전 안내를 유지합니다. 모든 모바일 브라우저의 강제 회전을 보장하지 않습니다. 네트워크·저장 계약은 그대로인 호환 PATCH이며 0.12.0 방 namespace와 SDK·Rapier pin을 유지합니다. 실제 Edge 가로·세로 전환, 작은 가로, PC 및 RTC 검증 결과는 해당 PR에 기록합니다. 물리 모바일 기기의 센서·노치·브라우저 검증은 별도이며 데스크톱 터치 에뮬레이션과 구분합니다.

## Hold 차지·모바일 조준·사람 투척 0.13.0

차지 버튼과 점프의 실제 held 명령을 매 틱 확인합니다. 피격·날아감·구르기·회복 중 계속 누르면 시작 가능한 첫 틱에 차지를 시작하며, 공격 쿨다운에서는 차지를 기다리되 짧은 할퀴기는 유지합니다. 실제 release에서만 발사하고 cancel·blur·화면 회전·사망에서는 발사하지 않고 의도를 해제합니다. 모바일 공격 버튼을 누른 손가락으로 드래그하면 기존 시점 감도와 같은 조준을 합니다. 처음 6px 떨림은 무시하며 버튼 밖에서도 충전을 유지합니다. 왼손 이동과 오른손 충전+조준을 함께 사용할 수 있습니다.

사람 모델은 0.15.0에서 축소 전 0.12.1 커밋 d82b22485b79407006b7c57749a3d6b1d587c1fb의 배율 3.10·높이 12.1675·z=-8.6·라벨 y=12.25로 복원했습니다. 해당 원본에는 사람 신체 강체가 없었으므로 축소 때 추가한 캡슐도 제거했습니다. 카메라로 크기를 숨기지 않습니다. A는 초록 옷의 근접 손바닥/쓸기, B는 주황 옷과 색깔 장난감 공의 투척 성향입니다. 투척 조준은 1.5초 준비 중 추적하다 마지막 450ms에 고정되고 준비 동작 후 발사합니다. 탑에서 블록을 가져오지 않는 별도 장난감 공을 던지므로 탑을 공짜로 해체하지 않습니다.

대표 비교는 LV4 풀차지 고양이: 질량 3.375, 속도 14.286, 발사 운동량 48.214입니다. 투척 질량 2, 발사 속도 20, 발사 운동량 40으로 설정했고 실제 접촉 충격량을 Rapier contact manifold에서 측정합니다. CCD 강체의 접촉만 충격을 전달하고 별도 임펄스를 중복 적용하지 않습니다. 0.15.0의 공은 접촉 뒤에도 남아 굴러다니고 잠들 수 있는 자유 회전 동적 구체입니다. TTL·접촉 소비·추가 접촉 임펄스는 없습니다. 이미 불안정한 탑의 후속 물리 붕괴도 차단하지 않습니다.

새 투사체 상태와 인간 패턴이 기존 버전과 함께 실행될 수 없어 MINOR 0.13.0 namespace로 분리합니다. SDK·Rapier pin 및 기존 Pages 배포는 유지합니다. 대표 PC/모바일·2인 RTC·충격량 검증과 실제 측정값은 PR에 기록합니다. 물리 모바일 및 iOS Safari는 별도 미검증 범위입니다.

대표 Edge 측정: LV4 풀차지 대시의 누적 Rapier 블록 접촉 충격량은 91.10(대시 구동 유지 포함), 단발 투척은 표적 높이 0.35/3.5/7에서 34.83/33.68/23.78이었습니다. 세 정상 탑 시나리오 모두 단발 후 흩어진 블록 0, 게임 계속 진행이었고, 이미 지지대가 불안정한 별도 시나리오는 실제 물리 붕괴가 계속됐습니다. 이는 한정된 대표 배치의 측정값이며 모든 각도·무게·불안정 상태의 보편 상한을 의미하지 않습니다.

## 투척물 정정 0.14.0

탑의 일반 젠가는 질량 20, 크기 1.07×0.70×3.48입니다. 질량 2인 투척물을 같은 젠가 외형으로 표현한 부분을 정정했습니다. 사람 B는 분홍·크림·민트색 장난감 공을 들고 던집니다. 공은 반경 0.45의 구형 Rapier 충돌체이며 질량 2·발사 속도 20·운동량 40, 기존 조준 추적→450ms 방향 고정→발사·첫 접촉 소비 흐름을 유지합니다. 탑의 일반 젠가 질량·크기·물리는 변경하지 않았습니다. 이전 버전은 직육면체 투척물로 표시/충돌하므로 서로 섞이지 않게 0.14.0 방 namespace로 분리합니다. 패킷 형식과 SDK·Rapier pin은 그대로입니다. 이전 단발 측정치는 0.13.0 직육면체에 대한 기록이며 새 공의 대표 접촉 측정은 해당 PR에 기록합니다.

## 사람 복원·지속 물리 공·쌓기 표현 0.15.0

크기를 줄이라는 요청이 아니었으므로 인간은 축소 직전 실제 코드로 복원했습니다. 모델 배율 3.10, 계산 높이 12.1675, 위치 x=±8.4/z=-8.6, 그림자 반경 2.25, 손 최대 사거리 1.65×3.10, 라벨 y=12.25입니다. 근접 표적 선택과 조준 범위도 원본의 전투 영역/클램프 기준으로 복원합니다. 잘못된 사람 명칭은 HUD·도움말·피격 안내·진단 필드까지 사람으로 정리합니다.

공은 질량 2·반경 0.45·발사 속도 20·운동량 40을 유지하는 CCD 동적 구체입니다. 마찰 0.55, 반발 0.15, 선형/각 감쇠 0.16/0.5를 적용하며 회전을 잠그지 않습니다. 공을 접촉 직후나 TTL로 삭제하지 않습니다. 굴림·바닥/고양이/젠가/다른 공 접촉과 sleep/wake는 Rapier가 결정합니다. 충돌 후 고양이의 실제 속도 변화에 맞춰 200ms 제어 유예와 피격 상태를 적용하며 접촉 임펄스를 더하지 않습니다. 기존 삭제 경로 때문에 바닥을 먼저 맞고 사라지던 공도 이제 남아 재접촉합니다. 원래 사람의 키 복원으로 위치 에너지가 커지지 않도록 투척은 기존 승인된 월드 높이(floor+3.77)의 손밑 던지기 앵커를 유지합니다.

라운드당 공은 최대 24개입니다. 상한에서 새 공을 던질 때 생성 순서상 가장 오래된 공 하나를 제거하고 새 공을 생성합니다. 같은 생성 tick이면 entity ID가 작은 공부터 교체하며, 호스트가 선택한 결과를 게스트가 그대로 표시합니다. 제거 시 물리 body/collider, 접촉 기록과 렌더 참조를 함께 정리합니다. 상한 미만에서는 시간 경과나 첫 충돌로 공을 삭제하지 않습니다. 상세 HUD에 공 개수, 사람 B 라벨에 오래된 공 교체를 표시합니다. 한 판 더에서 새 월드와 함께 초기화합니다. 이후 중력·마찰·반발이 만드는 접촉은 순수 물리이므로 발사 운동량 40은 평생 접촉 충격량 합의 상한을 뜻하지 않습니다.

쌓기는 한 사람이 다음 슬롯을 예약하고 집기→들기→운반→정렬→내려놓기→손떼기를 같은 자재 pose에서 표현합니다. 원래 신체를 늘리지 않고 손 사거리 밖은 보이는 집게로 연결합니다. 자재/집게는 표시 소품이며, 내려놓는 순간 같은 pose에서 기존 질량 20 Rapier 동적 블록 생성으로 인계합니다. 이미 존재하는 탑 블록을 이동/고정하지 않습니다. 공 quaternion/sleep 상태와 쌓기 계획을 호스트가 보내며 게스트는 물리를 중복 실행하지 않습니다. 새 상태 계약으로 0.15.0 namespace/protocol6을 사용합니다. 기존 hold 자동 차지·모바일 차지 드래그·질량 20 젠가·SDK/Rapier pin과 Pages 경로는 유지합니다.

## 공통 충격량 피해 0.15.1 (0.15.2에서 공격원 방향성 보완)

공 접촉 고정 16 HP, 사람 27/19 HP, 청소기 5 HP 및 박치기의 전체 상대속도/예약속도 피해를 제거했습니다. 고양이·먹이의 체력은 공·젠가·다른 고양이·먹이·청소기와의 실제 강체 접촉에서 같은 계산을 사용합니다. 젠가와 공에는 별도 가상 HP를 추가하지 않습니다. 바닥·가구의 이동/지지 접촉은 기존 이동 물리이며 새로운 낙하/벽 충돌 피해를 추가하지 않습니다. 질량은 공 2, 젠가 20 및 기존 성장식을 유지합니다.

Rapier 0.21.0의 contactImpulse는 법선 방향 충격량이며 단위는 게임 질량단위×거리단위/초입니다. SI 스케일을 별도로 지정한 게임은 아닙니다. force가 아니므로 dt를 곱하지 않습니다. 마찰 접선 충격량은 HP 계산에서 제외합니다. 각 60 Hz substep 직전 강체 선형/각속도를 보존하고, 접점의 법선 접근속도(v + ω×r)를 계산합니다. flipped manifold 방향과 회전 전후 접점 앵커를 반영합니다. 법선 접근속도 2 이상인 접점의 실제 법선 충격 벡터를 collider 쌍별로 합산한 크기가 J입니다. 지지력·단순 겹침·느린 굴림은 접근속도 조건을 통과하지 않습니다. 엔진이 회전 관성·유효 질량을 반영해 푼 J를 사용하며, 물체 전체 속도로 충격량을 추정하지 않습니다.

공통 공식은 J≥1, 대상 Δv=J/m>1일 때 min(60,ceil((Δv−1)×1.4)) HP입니다. 접근속도 조건은 실제 물리 접촉에 적용합니다. 별도 사람 강체가 없는 충격파와 할퀴기는 Rapier applyImpulse 전후 실제 선형 운동량 변화 m×|v후−v전|을 같은 피해 공식에 전달합니다. 접촉에 추가 넉백 임펄스를 더하지 않으며, 실제 solver 속도에 200ms 조향 유예와 강한 충격 피격 자세를 연결합니다.

한 collider 쌍의 접촉 구간은 한 번만 처리합니다. 여러 접점·manifold·60Hz substep·중복 이벤트는 별도 피해가 아닙니다. 두 물체가 분리되면 재충돌은 새 구간입니다. 독립 물리 충돌을 기존 피격 깜빡임 타이머로 차단하지 않으며 부활 보호 2200ms와 구르기 회피는 유지합니다. 한 번의 사람 휩쓸기에서 생긴 여러 파동도 대상 집합을 공유합니다. 공 FIFO 제거는 접촉 구간 기록까지 정리합니다.

체력·XP·피격 소유자는 기존 호스트 물리 시뮬레이션 하나입니다. 게스트는 확정 HP/동작/이벤트만 표시하며 물리 예측/롤백을 실행하지 않습니다. 같은 스냅샷 반복 수신이 피해를 다시 실행하지 않습니다. 0.15.1 방 namespace를 사용하며 패킷 protocol6과 SDK/Rapier pin, 기존 Pages Actions 배포를 유지합니다.

대표 실제 Edge 155 검증: 느린 실제 접촉/정지 공 및 질량20 젠가 지지력은 무피해, 강한 충격은 점진 피해·실제 변위, 분리 후 같은 공 재충돌, 동일 solver 재조회, 회전 젠가 접점 속도, 고양이끼리/청소기/사람/할퀴기 공통 경로, 질량2 공 25번째 FIFO, 실제 2인 게스트만 피해/표시 일치/중복 스냅샷 무피해를 확인했습니다. 무중력 질량1·2 정면충돌은 J=10.23999977로 m_eff×(1+e)×v_n=10.24와 일치했습니다. 검증 일부는 위치/속도 준비와 수동 고정 tick을 사용했고, 별도로 실제 실행 중 키 입력·2인 RTC를 확인했습니다. 실물 모바일·iOS Safari·4인/외부 NAT는 미검증입니다.

## 공격원 방향성 피해 0.15.2

수용 기준은 빠른 고양이가 정지/느린 공에 부딪혀도 고양이 피해는 0이고, 고양이에게 접근하는 공의 공격 강도에 따라 고양이 피해가 발생하는 것입니다. 물리 반작용은 그대로이며, 같은 접촉 충격량을 양쪽 체력 피해로 복사하지 않습니다. 공 전용 예외 없이 젠가·청소기·고양이·먹이에도 같은 공격원 규칙을 적용합니다.

공식 자료 대조: [Rapier contact graph](https://rapier.rs/docs/user_guides/javascript/advanced_collision_detection/)에서 broad-phase 후보와 실제 접촉, 법선/solver contact와 collider 순서를 구분하며, [Rapier ContactData 소스](https://github.com/dimforge/rapier/blob/master/src/geometry/contact_pair.rs)는 두 강체의 반대 방향 물리 충격량을 설명합니다. [Epic Damage in UE4](https://www.unrealengine.com/blog/damage-in-ue4?lang=en-US)는 공격원/피격 사건/피해 처리 모델을 게임별 규칙으로 구분합니다. 이 문서들이 아래 수식을 표준으로 지정한 것은 아닙니다. 엔진의 물리 응답과 게임 피해 소유권을 분리한 이번 게임의 선택입니다. 고정된 Rapier 0.21.0의 선언과 실제 엔진 비교도 함께 확인했습니다.

각 실제 접점에서 공격원→대상 법선을 n, 충돌 직전 접점 속도를 v공격/v대상이라 할 때 s=max(0,v공격·n), c=max(0,(v공격−v대상)·n), u=min(s,c)입니다. c≥2와 u≥2인 접점의 solver 법선 충격 벡터를 u/c 비율로 배분하고 합산한 크기가 방향별 J공격입니다. 기존 피해 곡선 min(60,ceil(max(0,J공격/m−1)×1.4))과 J공격≥1 조건은 유지합니다. 단위는 게임 질량단위×거리단위/초이며 마찰·렌더 속도·월드 총속도 크기를 피해로 쓰지 않습니다.

대상만 공격원 쪽으로 달려오면 s=0이므로 받는 공격 피해는 0입니다. 양쪽이 접근해 커진 상대속도는 공격원 자신의 속도 몫으로 제한합니다. 같은 방향 추격에서는 실제 속도 차이 c로 전달 강도가 줄고, 대상이 더 빨라 접촉하지 않으면 판정 자체가 없습니다. 첫 실제 접촉에서 양쪽 기여를 충돌 전 속도로 확정합니다. 정지 겹침의 0 충격량 접촉도 구간을 소비하므로 같은 접촉에서 반작용으로 얻은 속도를 역공으로 읽지 않습니다. 단순 broad-phase/아직 닿지 않은 예측 후보로는 공격 기회를 소비하지 않으며 분리 후 재충돌은 새 구간입니다.

사람 파동·할퀴기는 의도적으로 적용한 Rapier 임펄스를 명시적 human/cat 공격원으로 전달하며 대상의 기존 이동 속도를 공격 강도에 더하지 않습니다. 체력·피격 자세·표시와 2인 권위 구조, 부활/구르기 보호, 공2·젠가20 질량과 FIFO는 유지합니다. 방 namespace는 0.15.2이며 protocol6/SDK/Rapier pin/기존 Pages 경로는 유지합니다.

대표 실제 Edge 비교: 무중력/무감쇠 분리 fixture에서 고양이 속도12→정지 공은 원래 13 HP에서 0으로 수정됐고, 물리 J10.23999977과 두 강체의 충돌 후 속도/위치는 0.15.1과 정확히 같았습니다. 공 속도12→정지 고양이는 전후 동일13 HP입니다. 공 속도6/12의 피해6/13 HP, 양쪽 접근(공12/고양이6)도13 HP, 같은 방향 추격(공12/고양이6)은6 HP, 대상이15로 도망가면 접촉/피해0을 확인했습니다. 기본 중력·마찰·controller의 실제 WASD 고양이→정지 공은0 HP, 날아오는 공은15 HP였습니다. 숫자 차이는 방향별 배분 여부 및 중력/마찰을 분리한 fixture와 실제 지면 상황의 차이입니다. 실제2인도 움직이는 게스트→정지 공0, 공→게스트 피해·양쪽 HP 일치와 게스트 물리0회, 스냅샷 재적용 무피해를 확인했습니다. 위치/속도 준비 및 고정 tick을 사용한 fixture와 실제 실행/키 입력/RTC를 구분합니다. 실물 모바일·iOS·4인/외부 NAT는 미검증입니다.

## v0.16.0: fixed-arm Jenga carrying

The starting tower is now 16 layers (down from 22), and its cap is 17 layers (down from 26). This lowers the starting tower by 4.2 world units and the maximum by 6.3, while leaving one full reachable layer for human stacking. A human keeps the existing model scale, walks around the table and up its existing ramp, grips one real mass-20 Rapier block with a spherical hand joint, carries it near the body, then raises and aligns it with a fixed two-segment arm before releasing it to free physics. Strong impacts can release the grip. No camera snap, extra platform, or ladder is added. The multiplayer namespace/protocol advances to 0.16.0/7 so old snapshot readers do not mix with this scene state.


## v0.17.0: human Jenga stacking and the starting tower

The starting tower now has 8 layers and the cap remains 17. A human keeps the existing 3.10 model scale and fixed two-segment arm, walks from the supply table along the existing route and ramp, and carries the same dynamic mass-20 Rapier block from pickup through release. A target-velocity-aware PD controller applies impulses to the dynamic body while a torque controller keeps its orientation; the body is never directly repositioned or changed to kinematic. Pickup waits for stable hand contact, and the human stops residual walking motion before carrying so the floor-to-table transition happens on the ramp. The block is gradually aligned, lowered, released, and left to settle under Rapier physics; disturbances can move it or break the grip. No camera snap, platform, or ladder is added. Human scale, arm reach, block mass, toy-ball mass/speed, and damage rules are preserved. The multiplayer namespace/protocol advances to 0.17.0/8 for the changed starting world.

## v0.17.1: faster tower-side human Jenga stacking

The initial 8-layer tower, 17-layer cap, human scale (3.10), and fixed two-segment arm remain unchanged. Each human moves to one work point beside the tower, bends down to pick up a nearby real mass-20 dynamic Rapier block, lifts it toward the body, turns toward the tower, and places and releases that same body with a short alignment pause. The former repeated supply-to-tower carry route is removed. The block stays under impulse-driven physics throughout the handoff and can still be disturbed or released by impacts. Placement checks the fixed arm reach before starting; a target outside reach is left unbuilt rather than reached by stretching the arm.

The multiplayer namespace/protocol advances to 0.17.1/9 for the changed human build sequence. Camera, cat movement, block mass, and toy-ball mass and damage rules remain unchanged.


## v0.17.2: physics-driven cat escape from wedged contacts

When a cat keeps a movement, dash, or roll intent but makes almost no progress for 760 ms, short Rapier raycasts look for a clearer horizontal exit or open space overhead. The cat receives one capped impulse, then waits through a cooldown; if every ray is blocked, it gets a small physical retreat impulse opposite the held direction. Recovery only adds impulses to the existing dynamic body. It never relocates the cat, changes contact filters, alters damage, or runs without player intent.

The multiplayer namespace/protocol advances to 0.17.2/10 for the revised host simulation.


## v0.17.3: cause-directed human reactions

The host tracks a cat's directional Rapier contact with a block only when that contact also produces real block movement. Both people first flinch and look back at the shaken block; the closer person braces with their free fixed-length arm, then looks to the exact cat owner. After a short nonverbal reaction, that person's existing attack pattern targets the responsible cat. Repeated contacts are debounced, and the building hand, block carry cycle, and player input remain active throughout. Reactions are included in host snapshots so two-player viewers see the same owner-directed response.

The multiplayer namespace/protocol advances to 0.17.3/11 for the added reaction snapshot fields. No explanatory popup or new attack type is introduced.


## v0.17.4: fixed-arm carrying, path checks, and reachable placement

Human shoulder/rest-hand anchors now use model-local coordinates once before applying the existing 3.10 scale, fixing the previous doubled-scale reach error. A person walks to the supply, bends to pick up one real mass-20 dynamic Rapier block, raises it toward the body at a controlled speed, walks toward the tower at a slower carry pace, turns at chest height, then lifts/aligns that same body for placement. Translation and orientation use capped Rapier impulses and torque; the body is never teleported or made kinematic. The rendered wrist follows the block's actual surface contact after each physics step, while the two-segment arm renderer stays capped at its original 5.115-unit reach. Impacts may shake or release the block.

Work-point selection checks the fixed-arm reachable path for pickup, carry, raised approach, alignment, and lowering, with a larger reach reserve for high targets. If no complete path fits, the person skips that slot without spawning a carried block, changing scale, or stretching the arm. In isolated Chrome gameplay, the normal next-layer slot and a layer-12 target placed and settled; a layer-16 target was cleanly rejected as unreachable with character scale still 3.10. The exact highest reachable layer depends on slot and stance; layers 13–15 were not exhaustively measured. The 8-layer start, 17-layer cap, 20-unit block mass, camera, cat movement, and damage rules are unchanged.

The room namespace/protocol advances to 0.17.4/12 for the revised build simulation.

## v0.17.6: stationary human stacking and cat-directed reactions

People now remain at a fixed tower-side work position. A single real mass-20 dynamic Rapier block appears in the waiting hand, stays that same body through a short lift, raised approach, careful alignment and lowering, then releases to Rapier physics. The existing 3.10 human scale and 5.115-unit fixed two-segment reach stay intact. A higher clearance supports a layer-12 placement, and an alignment timeout releases a genuinely obstructed block and marks that slot unreachable rather than leaving a builder stuck.

An actual directionally attributed cat-to-block Rapier impulse starts a nonverbal human response: surprise, a protective brace, then anger directed toward the responsible cat. The impulse event uses the solver contact point rather than an uninitialized render cache, and the response is carried in multiplayer snapshots. No explanatory center text, new attack type, platform, ladder, camera snap, or cat/damage physics change is introduced. The room namespace/protocol advances to 0.17.6/14.
## 0.17.6 verification snapshot

Local Chromium gameplay checks completed a normal 8-layer placement in 4.03 s and a layer-12 placement in 6.50 s. Both kept the human stationary at scale 3.10 and preserved one real dynamic mass-20 body through release; the block settled under Rapier. A layer-16 target was rejected without retrying or creating a carry body. An 844×390 landscape viewport showed the touch controls and active play. Two separate browsers matched the carried block ID, mass, and stage with a 0.00025-unit position delta. A real Rapier cat impact emitted the owner-attributed flinch→brace→anger reaction and moved a tower block; one block fell while play continued.

Playwright used Chrome because installed Edge 155 exited during launch with a crashpad `TransactNamedPipe` error (0x6D). Mobile hardware and placements above layer 12 were not covered.


## v0.18.0: human builders walk the Jenga block

Human builders alternate turns and walk 0.48 units toward the tower before pickup. Their existing 3.10 scale and two-segment 5.115-unit arm reach stay fixed. One real mass-20 Rapier cuboid remains in contact through pickup, lift, raise, align, extend, lower, and settle; it is released to Rapier physics before the hand retracts. A capped point-impulse and torque controller move the same dynamic body. There is no kinematic hand anchor or body-position teleport. A real ball impact can wobble the carried block; if the existing grip thresholds are exceeded, the block is released. Builders do not attack while stacking.

The full carry path is checked before a block is spawned, and an unreachable slot is marked instead of extending the arm. The 17-layer tower cap, human size, block mass, cat and ball physics, directional damage, and camera behavior remain unchanged. The fixed human does not reach every height in the current table layout: after the initial layer-8 placements complete, the next plan at level 9 fails reach preflight. Supporting more height requires a separately approved physical access or layout design.


## v0.18.1: 2× human builders reach the 26-layer tower

The builders now use scale 6.20—exactly twice the canonical 3.10 human size—with the same upper-arm and forearm proportions and a fixed 10.23-unit reach. They walk to a farther work stance and bend the elbow toward the work. Their waist, hips, and knees stay deeply crouched for low placements, then gradually straighten as the target rises. The pickup, carry, placement, and reach checks use the same height-based poses.

The game keeps an 8-layer starting tower, restores the historical 26-layer cap, and preserves mass-20 Jenga blocks. One real dynamic Rapier body moves through the handoff by capped impulses and torque, without kinematic anchoring or body-position teleporting. Building continues to suppress human attacks. Combat hit radii and toy-ball mass, speed, and radius remain unchanged; only the throw release anchor scales with the enlarged body. No ladder, platform, or camera snap is introduced. The multiplayer namespace/protocol advances to 0.18.1/16; packet fields and message types stay the same.


## v0.18.2: downward elbow pole and tall sealed room shell

The two-segment arm now keeps a stable down-and-out elbow pole during stacking, throwing, and slamming so the elbow does not flip upward as the wrist target changes. A render-only wrist cuff and smoothly constrained palm rotation follow the carried block orientation during the grip, then articulate for throw and floor-slam poses. Wrist rendering does not add physics joints or move the Rapier contact point; the one mass-20 dynamic block still stays at its physical hand contact. The production camera, builder scale (6.20), stand-off, crouch profile, 8-layer starting tower, 26-layer cap, and mass-20 Jenga blocks are unchanged.

The ceiling clears the 24.335-unit builders by 5 units; perimeter walls, ceiling mesh, and Rapier colliders derive from one shared shell geometry. The wall/roof overlap seals the former top seam, and a fixed ceiling collider closes the physical boundary. Intentional door openings between rooms remain open. Ceiling fixtures follow the raised roof. Multiplayer namespace/protocol advances to 0.18.2/17; packet layouts are unchanged.
## v0.18.3: raise interior room partitions to the tall shell

The v0.18.2 update raised the perimeter walls and ceiling but left the fourteen visible interior partition segments at their old 9-unit height. Their Rapier colliders were still 9 units high, the wall caps remained at y=6.20, and door casing trim remained about 9.35 units tall. This left low barriers inside the room around 6.20-scale builders.

The interior wall mesh, colliders, wall caps, door posts, and headers now derive from the same `HOUSE_SHELL` as the perimeter. The wall segments reach the ceiling overlap while their existing doorway gaps stay open. The tabletop/floor coordinate remains y=0; a standing builder is 24.335 units tall, the ceiling collision/mesh underside is y=28.725, and the perimeter and interior walls overlap it by 0.22 units. No camera framing, human scale, 10.23-unit arm reach, 8-layer start, 26-layer cap, or mass-20 block change was made. Multiplayer namespace/protocol advances to 0.18.3/18 for the changed static collision world.

## v0.18.4: unified dynamic impacts and claw strikes

Rapier now resolves every collider pair, while the gameplay attribution pass assigns HP damage only to cats and mobs. Attack direction comes from the bodies' actual pre-solver contact-point velocities and solver impulses; blocks, appliances, toy balls, and other dynamic objects keep their mass-and-inertia response without receiving HP.

Cat claw attacks use Rapier shape queries and apply a point impulse to the same dynamic collider they hit. The target's existing mass and rotational inertia determine its response; mob HP uses the shared damage calculation, and a block hit records the physical contact point for the existing human reaction. No collider-backed object is moved by a gameplay teleport or given an extra damage-only knockback.

A light claw hit on a mass-20 block a builder is carrying prompts a brief look and flinch while the point controller preserves hand contact. Stronger impacts keep the existing brace and anger response.

## 콤보 성장·사람의 가전 방해·외곽 거점 0.20.0

**메인 규칙**: 고양이는 젠가를 들이받아 성장하고, 사람은 집에 있는 물건으로 고양이를 쫓아낸다. 외곽 방의 거점을 부수면 그 방해가 멈춘다.

- **콤보 성장**: 호스트의 방향성 고양이→블록 유효 타격(`catBlockEvents`) 하나가 콤보 1타입니다. 창 2.5초 안에 이어지면 콤보 수가 배수(최대 ×8)가 되고, 타격마다 `ceil(충격 예산/20) × 같은 블록 반복 감가(1, .75, .5, .25, .1) × 배수` XP를 받습니다. 같은 블록을 400ms 안에 다시 밀어도 추가 타격이 아닙니다. 실제 HP 피해를 받으면 콤보가 끊깁니다. 레벨 문턱(0…83)·질량·박치기 속도 곡선은 그대로입니다.
- **먹이 제거**: 외곽 24곳의 쥐·딱정벌레·거미와 자동 재생성을 없앴습니다. 성장 원천은 탑 타격 콤보, 전동 쥐 처치(4), 거점 파괴(15), 청소기 정지(12)입니다.
- **분노 단계**: 두 사람의 분노(0~100)는 유효 타격의 severity × 12만큼 오르고 초당 1.5 내려갑니다. 손바닥(0) → 장난감 공(25) → 전동 쥐(50) → 로봇청소기(75) 순서로 집 물건이 해금됩니다. 라운드 초반은 손짓뿐이며, 콤보가 길수록 집이 시끄러워집니다.
- **거점 3곳**: 침실 장난감 상자(HP 3, 전동 쥐 9마리·호출당 3마리), 거실 청소기 도킹(HP 4), 현관 공 바구니(HP 3). 할퀴기로 부수면 15 XP이며 상자는 남은 쥐를 한 번에 쏟고, 도킹이 뽑히면 작동 중인 청소기는 40초 뒤 배터리가 바닥나 멈추고, 바구니가 엎어지면 사람 B의 보충 시간이 공 하나당 0.9초로 늘어납니다. 거점은 고정 Rapier 충돌체이며 HP는 게임플레이 귀속 패스가 소유합니다.
- **사람 동작**: 전동 쥐·청소기는 폰 앱으로 원격 호출하고(손에 든 폰 표시), 공은 바구니 6개를 다 던지면 B가 현관까지 달려가(2.4) 채워 옵니다. 자리를 비운 사람의 쌓기 차례는 식탁에 남은 사람에게 넘어갑니다. 전동 쥐는 침실에서 문·경사로를 거치는 고정 경로로 식탁까지 달려와 같은 높이의 고양이를 들이받습니다. 로봇청소기는 식탁에 올라오지 못하므로 도킹에서 거실 문을 지나 식탁과 두 경사로를 둘러싼 바닥(±19, ±22)을 순찰하며, 바닥에 내려온 고양이(거점 원정·낙하)를 돌진 대상으로 삼습니다.
- **HUD**: 화면 중앙 상단 콤보 배수·연속 타격·남은 창, 상세 HUD의 전동 쥐 처치·최고 콤보, 안내 화살표는 사람이 쓰기 시작한 거점을 가리킵니다. 결과 화면에 최고 콤보를 표시합니다.
- **멀티**: 콤보·분노·탄약·거점·청소기 생존 여부가 스냅샷에 추가되어 방 namespace 0.20.0 / protocol 19로 분리합니다. SDK·Rapier pin과 Pages 배포는 유지합니다.

## 타격 피드백 레이어 0.20.1

호환 PATCH입니다. 시뮬레이션·입력·네트워크·스냅샷 계약은 그대로이며(namespace 0.20.0, protocol 19 유지) 콤보 이벤트에 `blockId`·`dir` 필드만 추가됩니다. 설계 근거는 bloom-reference 타격감 종합 가이드 §3·§6·§7.2와 파티클 연구소의 `smash`·`sparks`·`debris`·`landing` 레시피입니다.

- **표현 전용 홀드(프리즈 프레임)**: 내 고양이의 유효 타격이 확정되면 **내 화면의 마지막 표시 프레임**(포즈·애니메이션 시간·모델)을 45ms(배수 ≥4면 65ms) 동안 그대로 다시 그리고, 끝나면 현재 시뮬 시각의 표시로 돌아옵니다. 호스트 틱·입력·패킷·스냅샷은 멈추지 않습니다. GameKit `PresentationRuntime`은 표시 시계가 마지막 capture보다 뒤로 가는 것을 금지하므로 과거를 읽어 따라잡는 방식은 쓰지 않고, 홀드 중에는 런타임을 호출하지 않습니다(그리기 코드는 마지막 샘플 모델을 읽음). 팀원의 타격은 내 화면을 멈추지 않습니다(협동에서 조작이 끊기지 않도록).
- **카메라 킥**: 랜덤 흔들림 대신 타격 방향 반대로 짧게 밀리는 방향성 오프셋(0.09, 초당 9배 감쇠). 조준·입력에는 영향이 없습니다.
- **접점 연출**: 타격받은 블록에 120ms 흰 섬광, 접점에서 타격 방향으로 튀는 속도 정렬 스파크 8~12개, 강타(배수 ≥4)에는 회전하는 나무 파편 5개. 블록이 처음 `fallen`이 될 때 착지 먼지. 모두 호스트의 실제 접점·방향을 읽으며 게스트도 같은 이벤트로 그립니다.
- **소리**: 콤보 수마다 피치 ×1.06, 동시 voice 3개 상한, 팀원 타격은 거리 18 안에서만 감쇠해 들립니다.
- **타격 연출 줄임**: 설정 화면 토글. 기기의 `prefers-reduced-motion`을 처음 값으로 쓰고, 켜면 정지·킥·스파크·파편만 끄고 숫자·섬광·소리는 유지합니다.

## 단계식 상승 0.21.0

**메인 규칙**: 탑이 무너지면 사람이 더 무거운 나무로 다시 쌓고, 고양이는 LV1부터 다시 자라되 이전 단계에서 이은 콤보만큼 뼈대가 무거워진다. 결과 화면·모드·시간 제한은 없다 — 한 판이 끝없이 이어진다.

- **전환**: 붕괴 관전(기존 종료 조건)이 끝나면 `beginRebuild` → 사람이 블록을 140ms마다 하나씩 치우고(떨어진 것부터), 비면 단계 +1·블록 질량 `20 × 1.5^(단계−1)`로 900ms마다 한 층씩 8층을 다시 세운다. 그동안 고양이는 자유롭게 움직이고 사람은 공격·쌓기를 쉰다. 새 탑이 서면 사람이 평소대로 돌아온다.
- **고양이**: 단계 전환 때 레벨·XP만 LV1·0으로. 콤보 창·분노·거점·사람 탄약은 그대로 이어진다. `legacy.comboSum += 그 단계 최고 콤보`, 질량 = `1 × 1.1^legacy × 1.5^(LV−1)`. 크기는 레벨만 따른다.
- **HUD**: 상단 제목에 `N단계`, 진행 문구에 블록 질량·재건 단계. 결과 화면과 "한 판 더"는 삭제했고 설정 화면에 "타이틀로 돌아가기"가 플레이 중에만 보인다.
- **멀티**: 스냅샷에 `stage{i,m,r}`·고양이 `legacy`가 추가되고 게스트는 호스트가 치운 블록을 같이 제거한다. 방 namespace 0.21.0 / protocol 20 (MINOR).

## 연쇄 콤보 0.21.1

**메인 규칙**: 차지 박치기가 블록에 닿는 순간 공격을 한 번 더 누르면 고양이가 공중으로 튀며 **그 입력이 곧 다음 풀차지 박치기**가 된다. 타이밍을 맞추는 만큼 이어지고, 빗나가거나 창을 놓치거나 맞으면 끝난다.

바운코의 GOLDEN/COYOTE 구조를 옮겼다(D-149). 바운코는 잔상 접촉이 창을 열고 탭이 돌진이지만, 와르르냥은 **박치기 접촉이 창을 열고 공격 입력이 다음 박치기**다. 자동 발사는 없다(D-148).

- **창**: 접촉 틱부터 GOLDEN 50ms(차지 100%) → COYOTE 150ms(차지 94%→70%). 접촉 전 100ms 안의 입력은 예약돼 접촉 순간 100%로 발사된다. 창은 한 번의 박치기당 한 번만 열린다(`dashSerial`).
- **링크**: 성공하면 `fireChainLink`가 먼저 위쪽 pop(7 m/s)과 블록 면에서 떨어지는 작은 뒷걸음(1.5 m/s)을 주고, 150ms(`popMs`) 뒤 공중에서 그 순간의 조준 방향으로 전진 박치기 임펄스를 준다(두 임펄스를 한 번에 주면 블록 면 마찰이 pop을 지워 버려 실측으로 나눔). 링크 직후 70ms는 입력 잠금(한 번의 물리 입력이 두 틱에 걸쳐 start edge로 들어오는 것 방지), 링크와 같은 틱의 접촉은 타격으로 세지 않는다. 조준은 그 순간의 시점. 콤보 수 = 링크 수 = XP 배수(`ceil(충격/20) × 링크`). 기본 최대 3링크(`DEF.combo.maxLinks`, 스탯 트리가 올릴 자리 `perks.chainLinks`)이고 상한에 닿으면 창이 열리지 않는다.
- **접촉 판정 보정**: CCD가 블록 면 바로 앞에서 고양이를 멈추면 접점 간격이 1e-5보다 커 '기하 접촉'이 아니었지만 솔버 충격량은 전달된다. 이제 `touching && solvedImpulse>0`이면 유효 타격이다(시작 거리에 따라 박치기가 누락되던 기존 결함).
- **종료**: 창 만료(timeout), 링크 박치기가 블록을 못 만남(miss), 실제 피해(hit), 새 수동 차지(restart). 일반 접촉·할퀴기 타격은 ×1 단타로 XP만 준다.
- **표시**: 창이 열리면 고양이 발밑에 금색 링(GOLDEN)이 크림색으로 번지며 사라진다(COYOTE). HUD는 `N 연쇄 · 지금 공격!`과 남은 창.
- **멀티**: 판정은 호스트 틱, 창은 전원 동일(접촉 전 100ms 예약이 지연을 일부 보전). 패킷·스냅샷 계약은 그대로(PATCH).

## 시작 전 스탯 트리 0.23.0

**메인 규칙**: 게임을 시작하기 전에 통산 기록으로 받은 포인트를 스탯 트리에 나눈다. 포인트는 판이 끝나도 사라지지 않고, 배분은 매 판 다시 한다.

- **기록**: GameKit `save` 모듈(`localStorageAdapter`, 접두사 `meow-tumble/`, 키 `legacy`, schema 1)에 `{bestStage, bestChain, collapses, allocation}`을 둔다. 읽지 못한 기록은 덮어쓰지 않고 `reset()` 뒤 새로 시작한다. `?save=memory`면 메모리 어댑터(디버그·시험).
- **포인트**: `최고 단계 × 1 + floor(붕괴 수 / 2)`. 첫 판은 1점.
- **노드 (각 최대 3)**: 🦴 뼈대(시작 질량 ×1.1) · 💥 박치기(기본 속도 +0.5) · 🔗 연쇄(최대 연쇄 +1) · ❤️ 체력(최대 HP +10) · 🐾 할퀴기(거점·전동 쥐 피해 +1). 창·쿨다운 같은 관용을 늘리는 노드는 두지 않는다(C-079).
- **흐름**: 혼자 시작 → 🌳 스탯 트리 → 이 빌드로 시작. 멀티는 대기실의 🌳 버튼으로 각자 배분하고, 게스트는 배분을 `perks` 패킷(type 95)으로 방장에게 보내 방장이 `resetWorld`에서 그 고양이에 적용한다(protocol 21, namespace 0.23.0).
- **기록 갱신**: HUD 주기마다 로컬 고양이의 단계·최고 연쇄·붕괴 수가 기록보다 크면 한 번씩 저장한다(호스트·게스트 공통, 스냅샷 값 기준).

## three.js 렌더러 0.24.0
- 직접 만든 WebGL 렌더러(셰이더·버퍼 관리 약 75줄)를 three.js(r170, importmap으로 jsDelivr 로드)로 교체했습니다. 이후 Blender에서 내보낸 glb 모델을 같은 scene에 올리기 위한 기반입니다.
- 게임 그리기 코드(`g.cube/orb/tube/cone/disc/ring/draw`)는 그대로입니다. 호출마다 풀링된 Mesh를 호출 순서로 정렬해 프레임 끝의 `g.render()` 한 번으로 제출합니다. 기존 톤 셰이더(태양·조명 램프·아틀라스 재질)는 `ShaderMaterial`로 그대로 옮겨 화면이 같게 유지됩니다.
- 집 정적 지오메트리는 한 번 합쳐 BufferGeometry 배치로 만듭니다. 시뮬레이션은 렌더러를 읽지 않습니다.
- 검증: 같은 시나리오(시작·탑 접근·박치기)의 전후 캡처 비교와 호출 수 182 동일. 실제 GPU 프레임 시간은 미측정입니다(검증 환경은 SwiftShader).

## 첫 모델: 젠가 블록 0.24.1
- Blender 5.2에서 모서리를 깎은 블록(`assets/models/block.glb`, 96 정점, 4.5KB)을 만들어 탑 블록을 이 모델로 그립니다. 제작 스크립트는 `assets/src/block.py`이고 Blender에서 실행하면 같은 glb가 나옵니다.
- 모델은 자기 바운딩 박스를 기준으로 물리 크기에 맞춰 스케일합니다(`renderer.modelSize`). 로드에 실패하면 기존 큐브로 그립니다.
- 하이라이트·타격 섬광 껍질도 같은 모델을 씁니다.

## 고양이 모델 0.25.0
- 고양이의 몸·머리·귀·발을 Blender에서 만든 모델(`assets/models/cat.glb`, 4개 메시 약 2.5K 정점)로 바꿨습니다. 제작 스크립트는 `assets/src/cat.py`입니다. 포즈(squash·stretch·구르기·튕김·꼬리·할퀴기)는 기존 코드가 그대로 계산하고, 도형만 모델로 바뀝니다.
- 머리에 볼·주둥이·눈(흰자·눈동자·하이라이트)·코를 한 메시로 넣어 그리기 호출이 줄었습니다(눈·코·귀 안쪽 도형 제거). 귀는 안쪽 분홍 면이 있고, 발에는 발가락과 분홍 패드가 있습니다.
- 정점색: glb의 `COLOR_0` 알파를 틴트 마스크로 씁니다(알파 1은 코트 색을 따르고, 0은 모델에 칠한 색 그대로). 그래서 멀티 4색 고양이에도 눈·코·귀 안쪽이 물들지 않습니다.
- 모델 로드는 필수입니다(실패하면 오류 화면). 블록의 큐브 대체 경로는 없앴습니다.
- 디버그(`?debug=1`): `inject.look(yaw,pitch)`, `inject.orbit(angle)`로 카메라만 돌려 고양이 얼굴을 확인할 수 있습니다(게임 카메라는 항상 뒤에 있어 얼굴이 안 보입니다).

## 사람 모델 0.26.0
- 사람의 몸통·엉덩이·머리(귀·코 포함)·머리카락 2종·신발·손을 Blender에서 만든 둥근 모델(`assets/models/human.glb`, 7개 메시 약 1.7K 정점)로 바꿨습니다. 제작 스크립트는 `assets/src/human.py`입니다. 각진 큐브 조합이던 몸이 모서리가 둥근 인형 형태가 됩니다.
- 팔다리·표정(눈·눈썹·입)·어깨 띠 같은 상태별로 움직이는 부분은 기존 코드 그대로입니다. 어깨 띠는 둥근 몸통과 맞지 않아 뺐습니다.
- 디버그(`?debug=1`): `inject.shot(eye,at)`으로 카메라를 임의 위치에 두어 사람을 가까이서 확인할 수 있습니다(`inject.shot(null)`로 해제).

## 킹받는 고양이 0.26.1
- 고양이 얼굴을 눈 크게 뜬 얼굴에서 얄미운 얼굴로 바꿨습니다. 눈은 작게, 눈꺼풀은 반쯤 덮고, 눈동자는 한쪽으로 흘기며, 눈썹은 한쪽만 올리고, 입꼬리는 한쪽만 올라갑니다. 모델(`assets/src/cat.py`의 `head`)만 바뀌고 게임 코드는 그대로입니다.

## 점눈 + 표정은 입으로 0.26.2
- 고양이 얼굴을 점 두 개 눈으로 단순화하고, 표정은 입에 몰았습니다. `ω` 고양이 입의 오른쪽 입꼬리를 올려 보조개 선을 넣고, 송곳니를 하나 내밉니다. 눈썹과 눈꺼풀은 없앴습니다. 모델(`assets/src/cat.py`의 `head`, 프리셋 `final`)만 바뀝니다.

## 수염은 볼에서 0.26.3
- 고양이 수염의 시작점을 코 옆에서 볼 쪽으로 옮겼습니다. 코에서 뻗는 수염이 입 주변을 가로질러 입으로 만든 표정을 가렸기 때문입니다. 수염은 볼에서 옆으로만 뻗습니다.

## 짧은 수염 0.26.4
- 고양이 수염 길이를 약 절반으로 줄였습니다(얼굴 너비 밖으로 살짝 비치는 정도, 굵기도 가늘게). 점눈 + 입 표정 레퍼런스처럼 얼굴이 수염에 묻히지 않게 하려는 것입니다.

## 고양이 세부 다듬기 0.26.5
- 몸 비율은 그대로 두고 세부만 다듬었습니다: 꼬리 줄무늬 띠를 3개에서 7개로(끝으로 갈수록 가늘게), 등 무늬를 길게 넓힘, 입선을 굵게(굵은 `w` 입과 송곳니), 레퍼런스처럼 볼에 분홍 홍조.

## 고양이 뼈대와 전투 모션 0.27.0
- 고양이를 뼈대(13개: 몸통·머리·귀·발 4·꼬리 4)가 있는 스킨드 메시(`assets/models/cat-rig.glb`)로 바꾸고, Blender에서 만든 클립 11개를 게임 상태에 맞춰 재생합니다: `idle`, `walk`, `charge`(차지 웅크림), `dash`(돌진 늘임), `clawR`/`clawL`(할퀴기 와인드업→휘두름→복귀), `jumpUp`/`jumpDown`, `fly`(튕겨 날아감), `roll`(웅크림), `flop`(기절·쓰러짐).
- 클립은 시간으로 흘려보내지 않고 게임 상태로 되감습니다(차지 비율, 할퀴기 진행률, 구르기 웅크림 정도, 상태 경과 시간). 그래서 포즈가 시뮬레이션과 항상 맞고 멀티의 다른 고양이도 같습니다. 한 번에 한 클립이 포즈를 맡고 가중치가 부드럽게 넘어갑니다.
- 몸 전체의 변형(눌림·늘어남·말림·구르기 회전·흔들림)은 기존대로 코드가 한 행렬로 계산하고, 클립은 그 위에 팔다리·머리·귀·꼬리 움직임을 얹습니다. 코드로 그리던 몸·머리·귀·발·꼬리·수염 도형은 모두 사라지고 그리기 호출이 줄었습니다.
- 정점색 알파 틴트 마스크에 줄무늬용 값(0.5)을 추가해 꼬리·등 무늬가 고양이마다 다른 포인트 색을 따릅니다.
- 제작 스크립트: `assets/src/cat.py`(부위·얼굴), `cat_rig.py`(합치기·뼈대·스키닝), `cat_clips.py`(클립), `cat_build_all.py`(실행·내보내기). 안 쓰는 `cat.glb`는 삭제했습니다.
- 디버그(`?debug=1`): `inject.rigPose(클립, 0~1)`로 클립의 한 시점을 고정해 볼 수 있습니다(`rigPose(null)`로 해제).

## 경험치 일관화와 무너뜨림 목표 0.27.1
- **무너뜨림 목표**: 고정 32개는 탑(8층 × 3 = 24개)보다 많아 도달할 수 없었습니다. 이제 목표는 존재하는 블록 수의 절반(`DEF.round.winRatio` 0.5, 올림)입니다. 24개 탑이면 12개이고 HUD는 `무너진 블록 n / 목표`로 보입니다. 사람이 블록을 더 쌓으면 목표도 함께 올라갑니다.
- **박치기 경험치**: 충격량에 비례하던 값(`ceil(충격량 × 0.05)`)을 고정 1로 바꿨습니다(`DEF.combo.xpPerHit`). 블록 질량이나 속도에 따라 보상이 달라지지 않고 연쇄 배율(1·2·3…)만 곱해집니다.
- **레벨 곡선**: 레벨 경험치 기준을 `[0,2,5,9,14,…]`에서 `[0,8,20,36,56,80,108,140,176,216,260,308]`로 늦췄습니다(간격 8, 12, 16 … 4씩 증가). 1레벨 올리는 데 박치기 8번 안팎입니다.
- **일회성 보상**: 거점 파괴 15 → 8, 전동 쥐 4 → 2, 청소기 정지 12 → 6. 한 번에 여러 레벨이 오르지 않도록 레벨 한 칸(8) 이하로 맞췄습니다.

## 할퀴기 일관성과 탑 경험치 규칙 0.27.2
- **할퀴기 충격량**: `1.25 × 질량^0.32`(거의 안 늘던 값)에서 `1.25 × 질량`으로. 박치기처럼 질량에 비례합니다.
- **할퀴기 범위**: 판정 구(반지름 1.46·앞 1.16, 사거리 2.55, 정면 ±80°)가 연출(앞발·스트릭 끝 약 1.45, 폭 ±0.6)보다 1.5~2배 컸습니다. 판정을 연출에 맞췄습니다: 구 반지름 0.80·앞 0.95, 사거리 1.55, 정면 ±53°. 사거리는 블록 중심이 아니라 가장 가까운 면까지로 잽니다(긴 블록의 중심 기준이 어긋나던 문제). 모든 값은 고양이 크기(`catScaleForLevel`, LV1 0.6)에 비례합니다.
- **탑 경험치는 박치기(돌진 중 타격)만**: 할퀴기 긁기, 걸어서 부딪힘, 같은 돌진의 두 번째 접촉은 섬광·스파크만 나오고 XP와 콤보 수는 주지 않습니다. 전에는 셋 다 1 XP였고, 할퀴기 연타(320ms)로 4초에 19 XP(2레벨)가 들어왔습니다.
- 디버그 상태에 `clawAttacks`·`clawHits`를 노출합니다.

## 할퀴기 소량 경험치 0.27.3
- 할퀴기로 탑을 긁으면 휘두름 1회당 0.1 XP(`DEF.combo.clawXp`)를 줍니다. 한 번에 블록 여러 개를 긁어도 한 번만 지급합니다. 연타(320ms)로 초당 최대 0.3 XP라 돌진 단타(1 XP, 약 0.5 XP/초)와 연쇄(1+2+3…)가 우위입니다. 걸어서 부딪힘과 같은 돌진의 재접촉은 그대로 0입니다.

## 연쇄 연출: 소닉 호밍 어택 벤치마크 0.28.0
소닉 제네레이션즈 호밍 어택 한 사이클(표식 → 구체로 날아감 → 명중 섬광·파편 → 위로 튀어오름 → 다음 표적)을 프레임 단위로 뽑아 우리 연쇄와 비교해 반영했습니다.
- **공중 구간**: 연쇄 떠오름 150ms → 330ms(`DEF.combo.popMs`). 한 번 튀어 오를 때 꼭대기(약 1.3m)에서 다음 돌진이 나가 연쇄가 탑을 타고 올라갑니다. 떠오르는 동안 몸을 말아 앞으로 한 바퀴 돌고(구르기 클립의 웅크림 + 회전) 노란 반짝이가 자취로 남습니다. 돌진 때는 몸을 펴고 뒤로 흐르는 속도선이 생깁니다.
- **명중 연출이 연쇄 단계마다 커짐**: 정지(히트스톱) 45ms에 연쇄 1회당 +22ms(최대 110ms), 스파크 +5, 2타부터 블록 파편(+4), 흰 섬광과 블록 면 위의 방사 빛줄기(8개 + 연쇄당 2개, 크기 +35%).
- **락온 표식**: 연쇄 돌진이 나가면 다음 접촉 지점에 흰색 삼각형 표식이 크게 뜨고 접촉이 가까워질수록 고양이 쪽으로 좁혀집니다. 표식은 "어디를 때리는가", 발밑 금색 링은 "언제 누르는가"를 맡습니다.
- **수정한 회귀**: three.js 전환(0.24.0) 후 `g.render()` 호출 뒤에서 그린 3D(연쇄 창 금색 링)가 다음 프레임에서 지워져 한 번도 화면에 안 나왔습니다. 그리는 호출을 모두 마친 뒤 제출하도록 순서를 고쳤습니다.
- 실제 GPU(GTX 1660 Ti, 60fps)에서 예약 입력과 창 입력 연쇄 시나리오가 통과합니다(최대 높이 1.25m). 이 PC에서 소프트웨어 렌더링(SwiftShader)은 4fps라 타이밍 판정에 쓰지 않습니다.

## 연쇄: 뒤로·위로 튕기며 공으로 도는 반복 0.29.0
- 연쇄 링크마다 충돌 뒤 **위 약 2m·뒤 약 1.4m**로 튕겨 오릅니다(`popUpSpeed` 8.5, `popHopSpeed` 3.2, `popMs` 440). 공중에서 몸을 공처럼 말아 **초당 약 4.5바퀴** 돌고(`spinTurns`) 민트색 잔상이 아크를 따라가며, 꼭대기에서 다음 돌진이 나갑니다. 링크마다 탑을 약 1.85m씩 타고 오르며 한 사이클은 약 0.65초입니다.
- **마지막 링크도 같은 튕김**(`fireChainRebound`): 돌진 없이 위·뒤로 튕기고 착지할 때까지 공으로 돕니다(최대 1.3초). 사이클이 끊기지 않고 매 충돌이 같은 튕김으로 끝납니다.
- 락온 표식 높이를 새 아크에 맞췄습니다.
- 검증: GPU 시나리오 연쇄 best 2·최대 높이 1.85m, 추적에서 3타 + 마지막 튕김 y 4.7m·뒤 약 1.5m·착지까지 확인(입력 지연 12~90ms 5회 모두 3타 완성).


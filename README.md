# 와르르냥 · Meow Tumble

작은 고양이가 거대한 젠가 탑을 들이받아 무너뜨리는 3D 물리 액션 게임입니다. 연속 타격으로 성장하고 화난 사람과 집안 물건의 방해를 피하며 탑의 붕괴를 노립니다.

**[바로 플레이](https://byh-playground.github.io/meow-tumble/)** · [소개 영상](https://byh-playground.github.io/meow-tumble/#/showcase) · [BLOOM PLAYGROUND](https://byh-playground.github.io/bloom-world/playground/)

![와르르냥 · Meow Tumble 게임 화면](docs/gameplay.png)

## 주요 특징

- 강체 물리로 무너지는 젠가 탑
- 연속 타격과 성장 트리
- 사람과 가전제품이 방해하는 전장
- PC·터치 조작 및 최대 4인 플레이

## 플레이 방법

고양이를 움직여 탑을 공격하고 방해물을 피합니다. 콤보를 이어가며 성장하고 탑을 무너뜨리는 것을 목표로 합니다.

3D 그래픽을 지원하는 PC·모바일 브라우저에서 실행합니다. 외부 모듈을 불러올 때 인터넷 연결이 필요합니다.

## 로컬 실행

저장소 루트에서 다음 명령을 실행합니다.

```sh
python -m http.server 8000
```

브라우저에서 `http://localhost:8000/`을 엽니다. 로컬 개발에서는 원본 HTML과 모듈을 HTTP 서버에서 읽습니다.

## 관련 문서

- [의존성 기록](docs/dependencies.json)
- [개발 지침](AGENTS.md)
- [이전 README 기록](docs/readme-archive.md)
- [공통 개발 규칙](https://github.com/byh-playground/bloom-reference)

## Pages 배포

[Pages 워크플로](.github/workflows/pages.yml)는 PR과 게시 시 같은 절차로 `_site`를 만듭니다. 고정된 GameKit의 `browser-build.mjs stage _site`로 브라우저 코드와 공통 로더를 패키징하고 `browser-build.mjs verify _site`로 결과물을 검사합니다. 검증을 통과한 산출물만 게시하며 빌드 결과는 소스에 커밋하지 않습니다.

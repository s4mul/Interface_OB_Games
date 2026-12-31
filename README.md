# Interface OB Games · 멀티플레이 술래잡기

2025년 동아리 프로그래밍 전시회를 위해 4명이 개발한 Unity 게임 프로토타입입니다. 한 명이 술래가 되고 나머지 플레이어는 술래의 제한된 시야를 피해 움직입니다.

**개발 기간** 2025.05–2025.12 · **서버 담당** [김선우](https://github.com/s4mul)<br>
서버 구조 설계와 구현, 접속자별 씬 전환, 이동 동기화, Linux 전용 서버 테스트 환경 구성을 맡았습니다.

> 개발이 종료된 프로젝트입니다. 2025년 12월 3일 [마지막 통합본](https://github.com/s4mul/Interface_OB_Games/tree/4318018549ede4f4bcdbead1627811724061ff8c)을 기준으로 실행 화면과 서버 구현을 정리했습니다. 당시 확인한 동작과 남은 문제를 아래에 기록했습니다.

## 실행 화면

| 로비 · 클라이언트 4개 동시 접속 | 게임 맵 · 술래의 시야 |
| --- | --- |
| <img src="docs/images/lobby.webp" width="560" alt="네 클라이언트 창에 같은 배치로 표시된 네 명의 플레이어"> | <img src="docs/images/seeker.webp" width="340" alt="술래 주변의 좁은 영역만 밝게 보이는 게임 맵"> |

로비에서는 네 클라이언트가 각자의 시점에서 같은 플레이어 배치를 공유합니다. 게임 맵에서는 술래 주변만 밝게 보입니다. 오른쪽 화면은 클라이언트에 표시되는 시야 범위를 보여 줍니다.

## 서버 구조

전용 서버는 `NetworkScene`을 유지하고 클라이언트는 로비와 게임 맵을 오갑니다. 양쪽에서 Netcode for GameObjects의 기본 씬 관리를 끄고, 서버가 각 클라이언트의 로딩 완료 통지를 받아 캐릭터를 생성하도록 설계했습니다.

```mermaid
sequenceDiagram
    participant C as Unity Client
    participant R as ClientRelay
    participant S as SceneRelay
    participant B as ServerBootstrap
    C->>B: Connect
    B->>R: Spawn with client ownership
    B->>S: Register client and relay
    S->>R: Select lobby
    R->>C: Load lobby (ClientRpc)
    C->>R: Lobby loaded (ServerRpc)
    R->>S: Notify with sender ID
    S->>S: Spawn lobby player
    C->>R: Request GameMap
    R->>S: Forward scene request
    loop Each connected client
        S->>R: Send scene change
        R->>C: Load GameMap (ClientRpc)
        C->>R: GameMap loaded (ServerRpc)
        R->>S: Notify with sender ID
        S->>B: Replace lobby player by role
    end
```

### 접속부터 게임 시작까지

1. **접속 관리** · [ServerBootstrap](Assets/Scenes/ServerScript/ServerBootstrap.cs)은 접속자마다 [ClientRelay](Assets/Scenes/ServerScript/ClientRelay.cs)를 생성하고 해당 클라이언트에 소유권을 할당합니다. [SceneRelay](Assets/Scenes/ServerScript/SceneRelay.cs)는 클라이언트 ID와 통신 객체를 연결해 관리합니다.
2. **씬 전환** · 처음 접속한 클라이언트에만 로비 로딩을 요청합니다. 게임 시작 요청이 들어오면 등록된 클라이언트 각각에 게임 맵 전환을 지시합니다. 클라이언트는 비동기 로딩을 마친 뒤 서버에 씬 이름을 알립니다.
3. **역할별 캐릭터 생성** · 로비 로딩을 완료하면 서버가 플레이어를 생성합니다. 게임 맵 로딩을 마친 접속자는 기존 캐릭터를 제거하고 [GameManager](Assets/NetWorkManger/GameManager.cs)의 역할 정보에 따라 술래 또는 도망자 캐릭터를 생성합니다.

### 이동과 상태 동기화

[BasePlayer](Assets/PlayerScript/BasePlayer.cs)에서 각 클라이언트가 자신의 이동 방향을 읽어 `MoveServerRpc`로 전송합니다. 서버는 입력 방향과 이동 속도, 물리 시간 간격을 이용해 다음 위치를 계산하고 `Rigidbody2D.MovePosition`을 호출합니다. 위치는 `NetworkTransform`으로 동기화하고, 달리기 여부와 바라보는 방향은 소유자가 갱신하는 `NetworkVariable`로 공유합니다.

## 테스트 환경과 실행 순서

| 항목 | 당시 구성 |
| --- | --- |
| 엔진과 언어 | Unity 6 · 6000.1.15f1, C# |
| 네트워크 | Netcode for GameObjects 2.4.4, Unity Transport 2.5.2 |
| 서버 | Linux Dedicated Server, VirtualBox, Tailscale |
| 빌드 프로필 | 서버 [us.asset](Assets/Settings/Build%20Profiles/us.asset) · 클라이언트 [uc.asset](Assets/Settings/Build%20Profiles/uc.asset) |

1. Unity Hub에서 위 에디터 버전과 Linux Dedicated Server 빌드 모듈을 준비하고 프로젝트 루트를 엽니다.
2. 서버는 `us` 프로필에서 `NetworkScene`이 첫 씬인지 확인하고 빌드합니다. [ServerBootstrap](Assets/Scenes/ServerScript/ServerBootstrap.cs)의 기본 포트는 `7777`입니다.
3. 클라이언트는 `InitScene`에서 [ClientBootstrap](Assets/Scenes/ServerScript/ClientBootstrap.cs)의 `serverIp`를 현재 서버 주소로 바꿉니다. 저장된 값은 당시 테스트 환경의 주소입니다. 서버와 포트를 맞추고 `uc` 프로필로 빌드합니다.
4. 서버를 먼저 실행한 뒤 클라이언트를 여러 개 실행합니다. 로비에서 각 창의 플레이어 수와 이동이 일치하는지 확인하고 게임 시작 후 역할별 캐릭터 생성 여부를 확인합니다.

위 순서는 저장된 빌드 프로필과 소스에 근거합니다. 문서 정리 시점에 Unity 빌드 및 멀티플레이 실행을 다시 검증하지는 않았습니다.

## 구현 범위와 회고

**확인한 동작** · 개발 당시 네 클라이언트를 연결해 플레이어 위치 동기화와 플레이어 간 충돌을 확인했습니다.

**남은 문제** · 맵 오브젝트와의 충돌 및 상호작용은 완성하지 못했습니다. 이동을 계산하는 서버가 클라이언트와 다른 씬을 유지하면서 맵의 충돌 정보를 충분히 갖추지 못했을 가능성이 있습니다. 당시 원인을 분리해 검증하지는 못했습니다.

**협업 과정** · 팀원들이 서로 다른 Unity 버전에서 맵과 서버를 개발하고 프로젝트 후반에 한꺼번에 합치면서 연동 문제를 늦게 발견했습니다. 이후 온라인 저지 프로젝트에서는 모듈별 작업 영역을 나누고 개발 중에도 통합 테스트를 수시로 진행했습니다.

## 개발 기록

- [11월 서버 프로토타입](https://github.com/s4mul/Interface_OB_Games/tree/19cc3033bb497773a7a44f5f822ac2ad54a72366)에서는 모든 클라이언트의 로딩을 기다린 뒤 플레이어를 스폰 지점에 배치했습니다.
- [12월 통합 작업](https://github.com/s4mul/Interface_OB_Games/commit/c7af913)에서 서버 스크립트가 별도 이력에 다시 추가됐습니다. 이후 [역할별 생성과 이동 처리 변경](https://github.com/s4mul/Interface_OB_Games/commit/dd30df8)을 거쳐 현재 구조가 됐습니다.
- [서버 개발 이력](https://github.com/s4mul/Interface_OB_Games/tree/archive/server-history)에는 여러 브랜치에 흩어진 원본 커밋과 버전별 차이를 정리했습니다.

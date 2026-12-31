# Interface_OB_Games

인터페이스 프로그래밍 전시회에서 개발한 Unity 멀티플레이 술래잡기 게임의 서버 개발 기록입니다.

이 브랜치는 [2025년 12월 3일 통합본](https://github.com/s4mul/Interface_OB_Games/tree/4318018549ede4f4bcdbead1627811724061ff8c)의 파일을 기준으로 합니다. 서버 개발 이력이 여러 브랜치에 나뉘어 있어 원본 커밋을 함께 보존했습니다. README 외의 파일은 통합본과 같습니다. 다른 브랜치의 변경 사항을 모두 적용한 빌드가 아니므로 후속 개발은 원본 브랜치에서 시작하세요.

## 서버 동작

1. [ServerBootstrap](Assets/Scenes/ServerScript/ServerBootstrap.cs)이 전용 서버를 시작하고 접속자마다 ClientRelay를 생성해 소유권을 할당합니다.
2. [SceneRelay](Assets/Scenes/ServerScript/SceneRelay.cs)가 접속자별 로딩 상태를 관리합니다. [ClientRelay](Assets/Scenes/ServerScript/ClientRelay.cs)는 씬을 비동기로 불러온 뒤 서버에 완료를 알립니다.
3. 로비 로딩이 끝나면 서버가 플레이어를 생성합니다. 게임 맵 로딩을 마친 접속자는 기존 로비 캐릭터를 제거하고 [GameManager](Assets/NetWorkManger/GameManager.cs)가 결정한 역할에 맞는 캐릭터를 생성하는 경로를 사용합니다.
4. [BasePlayer](Assets/PlayerScript/BasePlayer.cs)의 MoveServerRpc가 이동 입력을 받아 서버에서 Rigidbody2D.MovePosition을 호출합니다.

## 구현 버전 비교

| 버전 | 확인할 내용 |
| --- | --- |
| [11월 서버 구현](https://github.com/s4mul/Interface_OB_Games/tree/19cc3033bb497773a7a44f5f822ac2ad54a72366/Assets/Scenes/ServerScript) | 로비에서 생성한 플레이어를 전원 로딩 후 스폰 지점에 배치하는 구조 |
| [12월 2일 통합 시점](https://github.com/s4mul/Interface_OB_Games/commit/c7af91385a27d8b9bb5be4ef76aae7a882d56420) | 11월 서버 구현의 C# 스크립트 5개가 동일한 내용으로 다시 추가됨 |
| [12월 3일 통합본](https://github.com/s4mul/Interface_OB_Games/tree/4318018549ede4f4bcdbead1627811724061ff8c/Assets/Scenes/ServerScript) | 게임 맵 진입 시 접속자별 역할에 따라 플레이어 교체. 기존 일괄 배치 호출은 주석 처리됨 |

맵 오브젝트 충돌과 상호작용은 미완성입니다. 이 기록은 소스와 Git 이력을 기준으로 작성했으며, 빌드 및 실행은 재검증하지 않았습니다.

## 서버 개발 관련 원본 커밋

아래는 보존 시점에 s4mul 계정이 작성한 커밋 29개입니다. 초기 설정과 병합 기록도 포함합니다. 팀원의 원본 커밋은 각 브랜치 이력에 함께 남아 있습니다.

| 날짜 | 커밋 | 원본 메시지 |
| --- | --- | --- |
| 2025-12-03 | [4318018](https://github.com/s4mul/Interface_OB_Games/commit/4318018549ede4f4bcdbead1627811724061ff8c) | fin |
| 2025-12-03 | [dd30df8](https://github.com/s4mul/Interface_OB_Games/commit/dd30df85487f99e7d8dd741149401ed4f5b2b419) | sleep |
| 2025-12-02 | [e300124](https://github.com/s4mul/Interface_OB_Games/commit/e30012450ab1d0f2bc294cd5b309d252d20d449f) | errordet |
| 2025-12-02 | [7462482](https://github.com/s4mul/Interface_OB_Games/commit/74624821269413ae57b40b863e4a2a3e70a9dbc2) | Merge branch '12/02' into old-state |
| 2025-12-02 | [daeeb8c](https://github.com/s4mul/Interface_OB_Games/commit/daeeb8caf76b141adaff93758d1c0df565d24e73) | Merge remote-tracking branch 'origin/12/02' into old-state |
| 2025-12-02 | [fa83676](https://github.com/s4mul/Interface_OB_Games/commit/fa836765461a5f2b5c3a7d9227d51f6594a4bdca) | semi |
| 2025-12-02 | [c7af913](https://github.com/s4mul/Interface_OB_Games/commit/c7af91385a27d8b9bb5be4ef76aae7a882d56420) | savepoint |
| 2025-11-28 | [19cc303](https://github.com/s4mul/Interface_OB_Games/commit/19cc3033bb497773a7a44f5f822ac2ad54a72366) | 스폰위치 지정 |
| 2025-11-28 | [1735631](https://github.com/s4mul/Interface_OB_Games/commit/1735631d8e3cd98af9475b24bd86dce00e6bfc5e) | SceneChange |
| 2025-11-15 | [06e1767](https://github.com/s4mul/Interface_OB_Games/commit/06e176784d8860dccf65906963a288fcef24e37c) | impliment server |
| 2025-11-15 | [6956a91](https://github.com/s4mul/Interface_OB_Games/commit/6956a91906526b79c68e36d7118d6a788c57a9c2) | Merge pull request #10 from s4mul/interactable |
| 2025-11-14 | [3443983](https://github.com/s4mul/Interface_OB_Games/commit/34439831727aeffa79be136ad3555144b8a479d5) | server done |
| 2025-11-12 | [39af022](https://github.com/s4mul/Interface_OB_Games/commit/39af022856460ea340a74772cfcf68ca62c4e6d2) | Merge pull request #7 from s4mul/clientMarge |
| 2025-11-12 | [308c430](https://github.com/s4mul/Interface_OB_Games/commit/308c430123fe0feb5ba61da5bfb9afbc512256e3) | 충돌 덮어쓰기 |
| 2025-11-11 | [e77d82e](https://github.com/s4mul/Interface_OB_Games/commit/e77d82eeba932e91d57a8b6494c3db16668dfafd) | NetworkSync |
| 2025-11-08 | [1ddc817](https://github.com/s4mul/Interface_OB_Games/commit/1ddc817e395d9380333e428ac88489915a8ae129) | serverbase |
| 2025-10-11 | [33199b2](https://github.com/s4mul/Interface_OB_Games/commit/33199b241934f943bb3521b5cea286fe6d01cc1a) | test (#3) |
| 2025-10-09 | [1bfa827](https://github.com/s4mul/Interface_OB_Games/commit/1bfa82789855549b963ff758bc0dfeab9e239e40) | Merge pull request #2 from s4mul/base-setting |
| 2025-10-09 | [65f3dbf](https://github.com/s4mul/Interface_OB_Games/commit/65f3dbf6c058ebe78fcc7f9402612c766bcc2c50) | add networkbutton |
| 2025-10-09 | [2f35161](https://github.com/s4mul/Interface_OB_Games/commit/2f351616202c705b9e4ebdd15f3f83c8ac9535d6) | base network setting |
| 2025-10-09 | [e59a132](https://github.com/s4mul/Interface_OB_Games/commit/e59a132150a377299d2f1b0774d44ad2f4f048e8) | base player setting |
| 2025-10-05 | [9473d54](https://github.com/s4mul/Interface_OB_Games/commit/9473d54178f9e0fc5541df681b184471950debe3) | test prefeb |
| 2025-09-25 | [41e9e1e](https://github.com/s4mul/Interface_OB_Games/commit/41e9e1e8f1bf5549bd06c95c83376ebfb53da618) | add Network component |
| 2025-08-19 | [631e522](https://github.com/s4mul/Interface_OB_Games/commit/631e522ecc230eaa97396c22f924b617acd3160e) | Initial Asset Setting |
| 2025-08-14 | [1412d7d](https://github.com/s4mul/Interface_OB_Games/commit/1412d7d25b0ec62e6200a599101db33c8021233d) | import Assets and give basic anime and movement |
| 2025-08-10 | [ed6d5dc](https://github.com/s4mul/Interface_OB_Games/commit/ed6d5dcb5d23e01f4105788c2e293e4104d235f7) | Update README.md |
| 2025-08-10 | [6fb16c5](https://github.com/s4mul/Interface_OB_Games/commit/6fb16c5d5bfdf7706cc2600a17ab35117c38a1ca) | change README.md |
| 2025-08-08 | [ee1f354](https://github.com/s4mul/Interface_OB_Games/commit/ee1f354a2f1ee2b5d303f4d077f75376eb545c4a) | Initialize base project |
| 2025-08-04 | [517c3ec](https://github.com/s4mul/Interface_OB_Games/commit/517c3ec2de423d3e356785da8141f39f6be6f122) | Initial commit |

## 보존한 브랜치 시점

- [old-state](https://github.com/s4mul/Interface_OB_Games/tree/4318018549ede4f4bcdbead1627811724061ff8c)
- [serverImpliment](https://github.com/s4mul/Interface_OB_Games/tree/19cc3033bb497773a7a44f5f822ac2ad54a72366)
- [ServerBase](https://github.com/s4mul/Interface_OB_Games/tree/e77d82eeba932e91d57a8b6494c3db16668dfafd)
- [NetworkMarge](https://github.com/s4mul/Interface_OB_Games/tree/39af022856460ea340a74772cfcf68ca62c4e6d2)
- [tmpClientMerge](https://github.com/s4mul/Interface_OB_Games/tree/6956a91906526b79c68e36d7118d6a788c57a9c2)
- [sync_sunwoo](https://github.com/s4mul/Interface_OB_Games/tree/9473d54178f9e0fc5541df681b184471950debe3)
- [dev](https://github.com/s4mul/Interface_OB_Games/tree/1bfa82789855549b963ff758bc0dfeab9e239e40)
- [Sun_prototype](https://github.com/s4mul/Interface_OB_Games/tree/1412d7d25b0ec62e6200a599101db33c8021233d)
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

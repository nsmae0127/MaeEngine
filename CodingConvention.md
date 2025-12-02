# Engine 팀 코드 컨벤션 (2025 Edition)

> 통합 버전  
> 10만 동접 이상 MMORPG 서버 엔진 전용

이 문서는 **모든 팀원이 반드시 지켜야 하는 절대 룰**입니다.  
위반 시 코드 리뷰 즉시 반려 + 재작성 요청됩니다.

---

### 1. 기본 철학

1. 10년 뒤 신입이 와도 "이 코드 우리 서버 코드다" 라고 한눈에 알아야 함
2. 운영 중 크래시 발생 시 스택 트레이스가 읽기 쉬워야 함
3. 개인 취향 절대 반영 금지 → 팀 룰 100% 준수
4. "내가 알아서 잘 짰다" 는 착각 금지 → 컨벤션 = 생존

---

### 2. 명명 규칙 (Naming Convention)

| 대상                  | 규칙                     | 예시                                    | 비고                           |
|-----------------------|--------------------------|-----------------------------------------|--------------------------------|
| 클래스 / struct       | PascalCase               | `class SessionManager`                  | 무조건                         |
| 함수 / 메서드          | PascalCase               | `void RegisterRecv()`                   | 무조건                         |
| 변수                   | camelCase                | `int32 playerId`                        | 무조건                         |
| private 멤버 변수      | `_` + camelCase          | `SOCKET _socket`                        |                                |
| 전역 변수              | `g_` 접두사              | `SessionManager g_sessionMgr`           | 전역은 최대한 지양             |
| static 전역/멤버       | `s_` 접두사              | `static int32 s_serverIndex`            |                                |
| 상수 / constexpr       | PASCAL_CASE              | `constexpr int32 MAX_PLAYER_COUNT = 100000` |                           |
| enum class 값          | PascalCase               | `enum class PacketId : u16 { Login = 1001 }` |                          |
| 매크로                 | ALL_CAPS_SNAKE_CASE      | `#define DISALLOW_COPY(TypeName)`       | 최소화 권장                    |
| 스마트 포인터 타입     | Ref 접미사               | `using PlayerRef = std::shared_ptr<Player>;` | **100% 필수**             |
| raw/unique_ptr         | Ptr 접미사               | `Player* playerPtr`                     |                                |
| 파일명                 | PascalCase (클래스와 동일)| `SessionManager.h`, `SessionManager.cpp`|                              |

#### 함수명 접두사 규칙

| 접두사   | 의미                              | 예시                        |
|----------|-----------------------------------|-----------------------------|
| `On`     | 이벤트/콜백 핸들러                 | `OnConnected()`, `OnRecvPacket()` |
| `Do`     | 비동기 IO 작업 시작                | `DoRecv()`, `DoSend()`      |
| `Handle` | IO 완료 처리                       | `HandleRecv()`, `HandleAccept()` |
| `Process`| 패킷/로직 처리                     | `ProcessPacket()`           |
| `Register`| IOCP 등록                          | `RegisterRecv()`            |

---

### 3. 절대 금지 패턴

```cpp
// 금지 사례들 (실제 운영 사고 유발)
int* pPlayer;                    // 헝가리안 표기법 금지
void player_move();              // snake_case 금지
void MovePlayer();               // 동사+명사 순서 금지 → PlayerMove() 아님
Player* player = new Player();   // raw new/delete 금지 → ObjectPool 사용
std::shared_ptr<Player> player;  // Ref 접미사 안 붙이면 경고
std::lock_guard<std::mutex> lock(m_mutex); // 변수명에 타입 정보 금지
using namespace std;             // 헤더 파일에서 절대 금지
```

---

### 4. 헤더 파일 규칙

```cpp
#pragma once                                    // 무조건 이거만

// include 순서 (이 순서 안 지키면 빌드 느려짐 + 의존성 꼬임)
1. 본 헤더 (예: Session.h)
2. Engine 내부 헤더
3. STL / 외부 라이브러리
4. Windows.h 계열 (가장 마지막!)

예시:
#pragma once

#include "Core/Types.h"
#include "Memory/ObjectPool.h"
#include "Container/RingBuffer.h"

#include <atomic>
#include <vector>
#include <queue>

#include <WS2tcpip.h>
#include <MSWSock.h>
```

---

### 5. 포인터 및 소유권 규칙
|상황|사용 포인터|예시|
|----------|-----------------------------------|-----------------------------|
|객체 풀에서 할당|SessionRef|SessionRef session = g_sessionMgr->Allocate();|
|임시 참조,SessionRef or raw|void Process(PlayerRef player)|
|절대 소유하지 않음|raw pointer,void Update(Player* player)|
|new/delete 직접 사용|금지|→ ObjectPool 필수 사용|

---

### 6. 주석 규칙

```cpp
/// <summary>
/// 클라이언트로부터 수신 완료된 패킷을 처리합니다.
/// 반드시 RingBuffer에서 완성된 패킷만 추출해야 합니다.
/// </summary>
/// <param name="transferred">수신된 바이트 수</param>
void HandleRecv(int32 transferred);

// 한 줄 주석은 // 만 사용 (/* */ 금지)
// TODO: 이름 작성 필수
// TODO: kimjc - 패킷 암호화 추가 필요
```

---

### 7. 포맷팅 도구 (자동 적용)

프로젝트 루트에 아래 두 파일 필수 배치:

#### `.clang-format`
```yaml
Language:        Cpp
BasedOnStyle:    Google
Standard:        c++20
IndentWidth:     4
TabWidth:        4
UseTab:          Never
ColumnLimit:     120
AccessModifierOffset: -4
AlignAfterOpenBracket: Align
AlignConsecutiveAssignments: true
AlignEscapedNewlines: Left
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: true
AlwaysBreakAfterReturnType: None
BinPackArguments: false
BinPackParameters: false
BreakBeforeBraces: Attach
NamespaceIndentation: All
PointerAlignment: Left
SpaceBeforeParens: ControlStatements
DerivePointerAlignment: false
SpacesInAngles:  false
SpaceBeforeCpp11BracedList: false
```

#### `.editorconfig`
```ini
root = true

[*]
charset = utf-8
end_of_line = crlf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4

[*.{h,cpp,hpp,cc}]
max_line_length = 120
ij_any_brace_style = next_line
ij_cpp_allow_space_after_colon_in_range_based_for = true
ij_cpp_space_after_comma = true
ij_cpp_space_before_comma = false
```

> Visual Studio 2022, Rider, CLion, VSCode + C/C++ 확장 모두 자동 적용됩니다.
저장 시 Ctrl+Shift+F 또는 Alt+Shift+F 누르면 자동 정렬 완료!

---

### 8. 최종 체크리스트 (PR 올리기 전 반드시 확인)

- [ ] 클래스명 PascalCase
- [ ] private 멤버는 _ 접두사
- [ ] shared_ptr은 Ref 접미사
- [ ] 함수명에 On/Do/Handle 접두사 적절히 사용
- [ ] raw new/delete 없음
- [ ] #pragma once 사용
- [ ] include 순서 준수
- [ ] clang-format 실행함 (Ctrl+Shift+F)

---

> 이 문서 미준수 시 코드 리뷰에서 즉시 Rejected 됩니다.
마지막으로 한 마디
"내가 편한 대로 짜는 코드" 가 아니라
"10년 뒤에도 유지보수 가능한 코드" 를 짜는 것이 진짜 프로입니다.

---

문서 유지보자: leemae
최초 작성: 2025-11-25
마지막 수정: 2025-11-25
---
title: "XNU 맛보기 #1 Mach port"
date: 2026-12-08 15:44:24 +0900
categories: [XNU]
tags: [xnu, mach, ipc]
---

## Mach Port

Mach의 Port는 Mach의 IPC에서 메시지가 움직이는 통로이다.

기본적으로 Linux의 Message queue와 비슷하다.

port는 태스크끼리, 혹은 태스크와 커널이 통신하기 위해 존재하는 큐이며, 커널에 존재한다.

port에 접근하기 위해서는 권한이 필요하다.

권한은 SEND, SEND_ONCE, RECEIVE가 있다.

각 task는 ipc_space를 하나씩 갖고있는데, 이를 port name space라고 한다.

port name space안에 is_table 이름을 가진 ipc_entry 배열이 존재하고, 인덱스 하나당 port 이름 1개이다.

port name space에는 task가 어떤 포트에 어떤 권한을 가지고 있는지 나타내는데, 그것을 ipc_entry구조체로 나타낸다.

ipc_entry는 두 필드로 이루어진다. ie_port는 이 엔트리가 가리키는 ipc_port의 주소이고, ie_bits는 그 포트에 대한 권한이다.

```c
struct ipc_entry {
    union {
        ...
        struct ipc_port *XNU_PTRAUTH_SIGNED_PTR("ipc_entry.ie_object") ie_port;
        ...
    };
    union {
        struct {
            ipc_entry_bits_t ie_bits;
            ...
        };
        ...
    };
};
```

따라서 task별로 port이름을 관리하기때문에, task A에서 P1의 포트이름이 0x30a여도, 같은 포트에 권한을 가진 task B의 P1의 이름은 다른 이름일 수 있다.

## 권한

해당 권한은 Port 자체에 존재하는게 아닌, task별로 지니고있다.

해당 권한들에 대해 간단히 알아보자.

SEND권한은 port에 메시지를 보낼수 있는 권한이다. 0개 이상 존재할수 있다.

SEND_ONCE권한은 port에 메시지를 한번만 보낼수 있는 권한이다. 0개 이상 존재할수 있다. 답장과 같은 기능에 이용된다.

RECEIVE 권한은 port의 소유주에게 부여되며, 메시지를 큐에서 꺼낼수 있는 권한이다. 1개만 존재할 수 있다.

만약 A가 B에게 메시지를 보내는 상황을 보자.

B에게 RECEIVE권한이 있고, A에게는 SEND권한이 없는 상황이다.

이럴때, RECEIVE권한이 있는 task B가 SEND권한을 A에게 부여해줘야 한다.

하지만 port에 대한 권한은 message로만 넘길 수 있다.

B가 A에게 권한을 부여해주기 위해서는, A에게 메시지를 보내야 하는데, B는 A의 어떤 port에도 권한이 없다.

결국, A 혹은 B가 자기 포트의 SEND 권한을 넘겨줘야 하는데 서로의 어떤 port에도 send권한이 없어 send권한을 주지 못하는 상황이 발생한다.

이를 해결하기 위해, bootstrap port라는 개념이 등장한다.

## Bootstrap Port

bootstrap port는 launchd가 RECEIVE를 갖고있는 포트를 의미한다.

launchd는 macOS의 핵심적인 태스크로, kernel이 부팅될때 가장 먼저 실행되는 user-space 태스크이며, 항상 pid 1을 할당받는다.

나머지 user-space 태스크들은 launchd가 생성하는 태스크거나, 그의 자손 태스크이다.

launchd 역시 태스크이기때문에 ipc_space를 갖고있고, 그 안에 bootstrap port에 대한 RECEIVE권한이 적힌 ipc_entry가 있다.

모든 태스크들은 생성시부터 해당 bootstrap port에 대한 SEND권한이 존재하고, port 이름은 전역변수 bootstrap_port에 저장되어있다.

모든 태스크들은 bootstrap_port에 대한 send권한을 갖기때문에, launchd는 태스크 사이에서 send권한을 전달하는 역할을 한다.

#### 권한 전송

태스크 B가 A에게 P1의 SEND권한을 주고싶다고 해보자.

mach_port_allocate 를 통해 P1 포트를 할당하고, B가 RECEIVE권한을 갖는다.

이후 B가 SEND권한을 만들고, bootstrap_register 를 통해 service_name과 SEND권한을 launchd에게 보낸다.

커널이 launchd의 port name space에 새 엔트리를 만들고 P1의 주소와 권한(SEND)를 저장한다.

launchd의 메모리에는 service_name → 포트이름 을 저장한다.

#### 권한 수신

A가 그 권한을 받을때, bootstrap_look_up을 사용해 bootstrap port로 service_name을 담은 메시지를 보낸다.

launchd 태스크는 메모리에서 service_name 을 통해 포트 이름을 찾는다.

launchd 태스크는 위에서 찾은 포트 이름을 바탕으로 port name space에 있는 권한(SEND)을 복사해 답장메시지로 A에게 보낸다.

커널이 A의 port name space에 P1의 주소와 권한(SEND)가 적고, A는 P1에 대한 SEND권한을 얻는다.

이후 메시지를 주고받을때마다 포트 이름을 주소로 변경해주는 작업을 커널이 처리한다.

---

> 티스토리에서 옮겨 온 글입니다. [원문 보기](https://f-pwny0.tistory.com/46)
{: .prompt-info }

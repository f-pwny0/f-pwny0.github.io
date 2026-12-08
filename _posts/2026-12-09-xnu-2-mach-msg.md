---
title: "XNU 맛보기 #2 mach_msg 실습"
date: 2026-12-09 00:16:51 +0900
categories: [XNU]
tags: [xnu, mach, ipc, mach_msg]
---

## mach_msg를 통한 통신

간단히 mach ipc를 이용해 만든 통신 프로그램이 있다.

### recv.c

아래 코드는 통신을 받는 코드이다.

`mach_port_allocate` 함수에서 port를 할당하는데, 현재 task가 RECEIVE권한을 가진 port를 할당해준다. 이때, port변수에 포트 이름이 저장되게 된다.

`mach_port_insert_right` 함수에서 RECEIVE권한을 이용해 해당 엔트리에 SEND권한을 만든다.

이 SEND권한은 다른 태스크에게 권한을 복사할때 사용한다.

`bootstrap_register` 를 통해 port의 service name과 SEND권한을 launchd에 전송한다.

kernel은 SEND권한과 주소를 launchd의 port name space에 적고, launchd는 service name을 자신의 메모리에 등록한다.

MYDATA의 구조체가 아래와 같다.

```c
typedef struct{
    mach_msg_header_t header;
    char data[0x30];
    mach_msg_trailer_t trailer;
} MYDATA;
```

trailer 는 send할때의 구조체에선 없는데, 이는 커널이 받는쪽에 자동으로 붙이는 값이라, recv할땐 이 구조체 크기까지 생각해줘야 한다.

`mach_msg` 를 통해 data의 입력을 대기한다.

```c
#include<stdio.h>
#include<mach/mach.h>
#include<servers/bootstrap.h>

typedef struct{
    mach_msg_header_t header;
    char data[0x30];
    mach_msg_trailer_t trailer;
} MYDATA;

int main(){

    MYDATA mydata = {0,};
    mach_port_t port;

    kern_return_t k = mach_port_allocate(mach_task_self(), MACH_PORT_RIGHT_RECEIVE, &port);

    k = mach_port_insert_right(mach_task_self(), port, port, MACH_MSG_TYPE_MAKE_SEND);

    k = bootstrap_register(bootstrap_port, "com.minjun.hello", port);

    mach_msg(&mydata.header, MACH_RCV_MSG, 0, sizeof(MYDATA), port, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);

    printf("RECV DATA : %s",mydata.data);

}
```

### send.c

`bootstrap_look_up` 은 launchd에게 "com.minjun.hello"로 등록된 port에 대한 권한(SEND)를 요청한다.

launchd가 권한을 복사해 답장을 보내면, 커널이 send.c의 port name space 엔트리에 port주소를 저장한 뒤 port변수에 port이름을 저장한다.

header의 내부 구조체 값을 지정해줘야 한다.

mach_msg_header_t를 구성하는 요소를 보자.

```c
typedef struct {
    mach_msg_bits_t   msgh_bits;
    mach_msg_size_t   msgh_size;
    mach_port_t       msgh_remote_port;
    mach_port_t       msgh_local_port;
    mach_port_name_t  msgh_voucher_port;
    mach_msg_id_t     msgh_id;
} mach_msg_header_t;
```
| 필드 이름 | 정보 |
| --- | --- |
| `msgh_bits` | remote, local 포트를 어떤 권한으로 다룰지 적는다. |
| `msgh_size` | message의 크기를 적는다. header 크기를 포함한다. 4의 배수여야 한다. |
| `msgh_remote_port` | 목적지 포트 이름이다. 커널이 이 이름을 사용해 엔트리를 찾아 권한을 검사한다. |
| `msgh_local_port` | 답장받을 포트 이름이다. 답장이 필요없으면 0으로 한다. |
| `msgh_voucher_port` | 보통 0이다. |
| `msgh_id` | 프로그램이 정하는 메시지 종류 번호이다. 커널 동작과 관계없다. |

이 예제에서는 `msgh_bits`를 `MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, 0)`으로 설정했다.

COPY_SEND는 권한을 쓰고도 내 엔트리에 그대로 남겨 두므로, 같은 포트로 여러 번 보낼 수 있다.

두 번째 인자 0은 답장 포트를 쓰지 않는다는 뜻이다.

만약 MOVE_SEND를 사용했다면, 한번의 전송 이후 다시 전송할 수 없다.

이후 mach_msg함수를 통해 전송해주면 두 프로세스가 통신하여 “Hello, World” 를 받게 된다.

```c
#include<stdio.h>
#include<mach/mach.h>
#include<servers/bootstrap.h>
typedef struct {
    mach_msg_header_t header;
    char data[0x30];
} MYDATA;
int main()
{
    mach_port_t port;
    MYDATA mydata = {0,};
    bootstrap_look_up(bootstrap_port, "com.minjun.hello", &port);

    mydata.header.msgh_bits = MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, 0);
    mydata.header.msgh_remote_port = port;
    mydata.header.msgh_size = sizeof(mydata);

    strcpy(&mydata.data, "Hello, World!");

    mach_msg(&mydata.header, MACH_SEND_MSG, sizeof(mydata), 0, MACH_PORT_NULL, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);
}
```

---

> 티스토리에서 옮겨 온 글입니다. [원문 보기](https://f-pwny0.tistory.com/47)
{: .prompt-info }

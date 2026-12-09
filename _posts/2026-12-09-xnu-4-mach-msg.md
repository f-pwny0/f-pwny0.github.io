---
title: "XNU 맛보기 #4 OOL Message"
date: 2026-12-09 13:25:38 +0900
categories: [XNU]
tags: [xnu, mach, ipc, mach_msg]
---

## OOL message

기본의 simple 메시지는 구조체에 실제 데이터를 복사하는 식으로 구성되었다.

이런 방식은 data부분이 늘어날수록 구조체 크기가 커지고, 복사비용이 커진다는 단점이 있다.

```c
typedef struct {
    mach_msg_header_t header;
    char data[0x30];
} MYDATA;
...
    strcpy(mydata.data, "Hello, World!");

```

이런 단점을 해결할수 있는 방법이 message에는 data의 주소와 크기만 전달하고, 실제 data는 message밖 메모리에 두는 OOL방식이다.

OOL로 메시지를 보내기 위해선 complex message로 만들어야 한다.

msgh_bits 에 MACH_MSGH_BITS_COMPLEX를 켜준 뒤, header뒤에 body, 그 뒤에 OOL descriptor를 붙인다.

```c
typedef struct{
    mach_msg_header_t header;
    mach_msg_body_t body;
    mach_msg_ool_descriptor_t desc;
} SDATA;
```

descriptor의 종류는 다음과 같다.

| type 값 | 이름 | 보내는 것 |
| --- | --- | --- |
| 0 | `MACH_MSG_PORT_DESCRIPTOR` | 포트 권한 1개 |
| 1 | `MACH_MSG_OOL_DESCRIPTOR` | 메시지 밖 메모리(데이터) |
| 2 | `MACH_MSG_OOL_PORTS_DESCRIPTOR` | 포트 권한 배열 |
| 3 | `MACH_MSG_OOL_VOLATILE_DESCRIPTOR` | 보내는 쪽이 계속 바꿀 수 있는 메모리 |

그 중, `MACH_MSG_OOL_DESCRIPTOR` 를 사용해 메시지를 전달하는 예제를 보자.

### send.c

simple 메시지와 보내는 구조체가 다르다.

simple message는 header, data로 구성되었다면 ool메시지는 mach_msg_body_t와 mach_msg_ool_descriptor_t가 추가된것을 볼 수 있다.

```c
typedef struct{
    mach_msg_header_t header;
    mach_msg_body_t body;
    mach_msg_ool_descriptor_t desc;
} SDATA;
```

또한, msgh_bits에 MACH_MSGH_BITS_COMPLEX비트를 켜서 complex메시지임을 표시한다.

mach_msg_body_t 에 descriptor 개수를 적는다. 여기서는 1개다.

mach_msg_ool_descripotor_t 의 필드를 적어준다.

```c
sdata.desc.address    = (void *)address;          // 보낼 데이터 주소
sdata.desc.size       = size;                     // 데이터 크기
sdata.desc.deallocate = FALSE;                    // 보낸 뒤에 해제 여부
sdata.desc.copy       = MACH_MSG_VIRTUAL_COPY;    // 전달 방식 (copy-on-write)
sdata.desc.type       = MACH_MSG_OOL_DESCRIPTOR;  // descriptor (여기선 OOL) 
```

```c
#include<stdio.h>
#include<mach/mach.h>
#include<servers/bootstrap.h>

typedef struct{
    mach_msg_header_t header;
    mach_msg_body_t body;
    mach_msg_ool_descriptor_t desc;
} SDATA;
int main()
{
    mach_port_t r_port = {0,};
    SDATA sdata = {0, };
    vm_address_t address;
    vm_size_t size = 0x4000;

    vm_allocate(mach_task_self_, &address, size, VM_FLAGS_ANYWHERE);

    bootstrap_look_up(bootstrap_port, "com.minjun.hello", &r_port);

    sdata.header.msgh_bits = MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, 0) | MACH_MSGH_BITS_COMPLEX;
    sdata.header.msgh_remote_port = r_port;
    sdata.header.msgh_size = sizeof(sdata);

    sdata.body.msgh_descriptor_count = 1;

    sdata.desc.address = (void*)address;
    sdata.desc.deallocate = FALSE;
    sdata.desc.size = size;
    sdata.desc.type = MACH_MSG_OOL_DESCRIPTOR;
    sdata.desc.copy = MACH_MSG_VIRTUAL_COPY;

    strcpy((char *)address, "Hello, World");
    mach_msg(&sdata.header, MACH_SEND_MSG, sizeof(sdata), 0, MACH_PORT_NULL, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);

}
```

### recv.c

recv.c가 받은 주소(desc.address) 는 send.c와 공유하는 메모리가 아닌, 커널이 recv.c 태스크에 새로 할당해준 주소이다.

따라서 값을 읽을때는 그 주소를 그대로 읽을 수 있으며 recv.c에서 해제를 해줘야 한다.

```c
    vm_deallocate(mach_task_self(), (vm_address_t)rdata.desc.address, rdata.desc.size);
```

```c
#include<stdio.h>
#include<mach/mach.h>
#include<servers/bootstrap.h>

typedef struct{
    mach_msg_header_t header;
    mach_msg_body_t body;
    mach_msg_ool_descriptor_t desc;
    mach_msg_trailer_t trailer;
} RDATA;

int main(){

    RDATA rdata = {0,};
    mach_port_t port;
    kern_return_t k = mach_port_allocate(mach_task_self_, MACH_PORT_RIGHT_RECEIVE, &port);
    k = mach_port_insert_right(mach_task_self_, port, port, MACH_MSG_TYPE_MAKE_SEND);
    k = bootstrap_register(bootstrap_port, "com.minjun.hello", port);

    mach_msg(&rdata.header , MACH_RCV_MSG, 0, sizeof(rdata), port, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);

    char* data = rdata.desc.address;
    printf("%s",data);

    vm_deallocate(mach_task_self(), (vm_address_t)rdata.desc.address, rdata.desc.size);
    
    
}
```
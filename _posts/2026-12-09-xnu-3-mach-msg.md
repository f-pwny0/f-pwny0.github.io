---
title: "XNU 맛보기 #3 답장 보내기"
date: 2026-12-09 09:10:38 +0900
categories: [XNU]
tags: [xnu, mach, ipc, mach_msg]
---

저번에는 단순히 한쪽에서 한쪽으로 메시지를 전송하는 코드를 짰다.

이번엔 저번 코드를 바탕으로 답장하는 코드를 만들어보자.

### recv.c

저번이랑 달라진 부분은 recv.c 에서도 메시지를 보내는 구조체와 코드가 추가된것이다.

그중 중요한 부분을 보자.

recv.c에서는 COPY_SEND를 이용해 나중에도 전송이 가능하게 코드를 짰다.

중요한 부분으로, 메시지를 받으면 받은 메시지의 header의 local_port와 remote_port가 뒤집히게 된다.

이때 값들이 내 태스크의 포트 이름으로 변경된다.

즉, 그대로 remote_port에 대답을 전송하면 된다.

```c
    sdata.header.msgh_bits = MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, 0);
    sdata.header.msgh_remote_port = mydata.header.msgh_remote_port;
```

```c
#include<stdio.h>
#include<mach/mach.h>
#include<servers/bootstrap.h>

typedef struct{
    mach_msg_header_t header;
    char data[0x30];
    mach_msg_trailer_t trailer;
} MYDATA;
typedef struct {
    mach_msg_header_t header;
    char data[0x30];
} SDATA;

int main(){

    MYDATA mydata = {0,};
    mach_port_t port;
    mach_port_t r_port;
    SDATA sdata = {0,}; 
    kern_return_t k = mach_port_allocate(mach_task_self_, MACH_PORT_RIGHT_RECEIVE, &port);
    k = mach_port_insert_right(mach_task_self_, port, port, MACH_MSG_TYPE_MAKE_SEND);
    k = bootstrap_register(bootstrap_port, "com.minjun.hello", port);
    mach_msg(&mydata.header, MACH_RCV_MSG, 0, sizeof(MYDATA), port, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);
    printf("RECV DATA : %s",mydata.data);
    

    sdata.header.msgh_bits = MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, 0);
    sdata.header.msgh_remote_port = mydata.header.msgh_remote_port;
    sdata.header.msgh_size = sizeof(sdata);

    strcpy(sdata.data, "Hello Ans!");

    mach_msg(&sdata.header, MACH_SEND_MSG, sizeof(sdata), 0, MACH_PORT_NULL, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);
}
```

### send.c

저번이랑 달라진 부분은 send.c 에서도 메시지를 받는 구조체가 추가된것이다.

아래 부분이 중요한데, msgh_local_port 필드에 답장 받을 포트 이름을 적어준다.

MACH_MSGH_BITS에도 local 필드에 MAKE_SEND로 값을 전달해준다.

MAKE SEND로 전달하는 이유는, l_port 포트에 대한 SEND권한이 send.c 태스크에는 없기에, COPY_SEND가 아닌, MAKE_SEND로 전달한다.

```c
    mydata.header.msgh_bits = MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, MACH_MSG_TYPE_MAKE_SEND);
    mydata.header.msgh_remote_port = port;
    mydata.header.msgh_local_port = l_port;
```

```c
#include<stdio.h>
#include<mach/mach.h>
#include<servers/bootstrap.h>
typedef struct {
    mach_msg_header_t header;
    char body[0x30];
} MYDATA;
typedef struct {
    mach_msg_header_t header;
    char body[0x30];
    mach_msg_trailer_t trailer;
} RDATA;
int main()
{
    mach_port_t port;
    mach_port_t l_port;
    MYDATA mydata = {0,};
    RDATA rdata = {0,};
    mach_port_allocate(mach_task_self_, MACH_PORT_RIGHT_RECEIVE, &l_port);

    bootstrap_look_up(bootstrap_port, "com.minjun.hello", &port);
    mydata.header.msgh_bits = MACH_MSGH_BITS(MACH_MSG_TYPE_COPY_SEND, MACH_MSG_TYPE_MAKE_SEND);
    mydata.header.msgh_remote_port = port;
    mydata.header.msgh_local_port = l_port;
    mydata.header.msgh_size = sizeof(mydata);
    
    strcpy(&mydata.body, "Hello, Wolrd!");

    mach_msg(&mydata.header, MACH_SEND_MSG, sizeof(mydata), 0, MACH_PORT_NULL, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);

    mach_msg(&rdata.header, MACH_RCV_MSG, 0, sizeof(rdata), l_port, MACH_MSG_TIMEOUT_NONE, MACH_PORT_NULL);

    printf("%s",rdata.body);

}
```
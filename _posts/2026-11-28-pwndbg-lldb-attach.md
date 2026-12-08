---
title: "MacOS pwndbg-lldb pwntools에서 lldb.attach하기."
date: 2026-11-28 03:59:52 +0900
categories: [macOS]
tags: [lldb, pwntools, pwndbg]
---

최근 MacOS쪽 공부에 관심이 생겨 공부해보려 하는데, pwntools에서 gdb.attach()가 안되는 상황을 보았다.

디버깅할때 정말 편한 기능인데 pwndbg-lldb이 pwntools에서 lldb.attach로 붙을수 있게 간단한 파이썬 코드를 작성했다.

나는 고스티 터미널을 사용하므로, 해당 코드는 고스티 터미널에만 사용할 수 있다...

```
import subprocess
from pwn import *

def attach(pro):
    pid = str(pro.pid)
    #subprocess.Popen(['pwndbg-lldb','-p',pid])
    script = f'''
    tell application "Ghostty"
    set cfg to new surface configuration
    set command of cfg to "/bin/zsh -ic 'pwndbg-lldb -p {pid}'"
    new window with configuration cfg
    end tell
    '''
    print(pid)
    subprocess.Popen(['osascript','-e',script])

if __name__ == '__main__':
    p = process('./test')
    attach(p)
    p.interactive()
```

해당 파일을 경로에 옮긴 후, 모듈처럼 사용할수 있게 한 뒤 실험해보았다.

```
from pwn import *
from macpwn import lldb
context.arch = 'aarch64'
context.os = 'darwin'

p = process('./test')

lldb.attach(p)
pause()

p.interactive()
```

![](https://blog.kakaocdn.net/dna/Zyt9S/dJMb99PnY3F/AAAAAAAAAAAAAAAAAAAAAOZOzdAMn50PdZsOkBmWkn7kuDoJBPTRuHFbbgNNTdeh/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=4h2qEr2mcjktdIhHzqQrmLiAFXQ%3D)

잘 붙는걸 확인할 수 있다!

---

> 티스토리에서 옮겨 온 글입니다. [원문 보기](https://f-pwny0.tistory.com/45)
{: .prompt-info }

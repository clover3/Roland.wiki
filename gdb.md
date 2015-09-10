

# GDB로 Coredump 보기

1. coredump 가 저장되려면 다음과 같이 설정을 해야 한다.

>  ulimit -c unlimited

2. 다음과 같이 gdb 를 실행한다.

> gdb [binary name] [core file name]

3. 

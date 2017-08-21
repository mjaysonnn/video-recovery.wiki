#### 프로세스
	- 실행되고 있는 컴퓨터 프로그램
	- 운영체제가 관리를 위해 붙인 이름
	- 자기 자신만의 주소 공간
	- 여러 개의 thread로 구성되어있다
	- kernel process랑 user process로 나눠져있음
		- kernel process는 운영체제에서 돌리는 process, 아무나 못 쓴다
	- 프로세스끼리 통신할때는 MPI로 한다.
#### Thread
	- CPU 코어에 스케줄 될 수 있는 최소 단위
	- Fetch-Decode-Execute 사이클 실행 단위
	- Stack, 프로그램 코드, PC, Register 등으로 이루어져있다.
		- Stack은 함수를 호출한다.
	-	멀티코어에서 OS는 각 코어를 하나의 프로세서로 취급을 한다.
	- Process를 이루는 가장 기본 단위이다.
	- CPU는 여러 프로세스의 명령어를 처리하기 위해 한번에 한 프로세스씩 옮겨다닌다.
		- Round Robin방식으로 다닌다.
		- 이를 Concurrent Execution이라도 하며 Context Switiching이라고 한다.
			- Context는 PC(Program Counter)에서 저장되어 있는 값들이다.

#### Thread 간의 통신과 동기화
	-	shared memory로 통신
	- 공유자원에 가한 변화는 다른 스레드가 감지 가능하다
	- 같은 장소의 메모리를 읽고 씀으로써 동기화와 통신이 가능하다
	- 디버깅이 힘듬
#### 프로세서 상태의 전이
	-	크게 Ready, Running, Blocked
	- Blocked는 Suspend하는 것이다. Running 하는 프로그램을 I/O 하드디스크에 access할 때 suspend 한다. 왜냐면 이 때 Running하는 애들은 놀기 때문이다.
	(더 찾아봐야할듯)
#### Context Switching
	-	Multitasking에 필수
#### Data Dependence
	- 서로 다른 연산 간의 실행순서
	- 병렬화는 실행순서가 없다
	- Flow Dependence -> True Dependence , Read after Write
	- Anti Dependence -> Write After Read, 둘이 바뀌면 큰일 난다. -> 제거가능
	- Output Dependence -> Write After Write, 둘이 바뀌면 큰일 남 -> 제거가능
	- Input Dependence -> Read After Read -> Don't Matter
	- Loop Dependence -> 제거 가능하지 않다, 병렬화 안됨
#### 동기화
	- 동기화의 주된 이유 -> 스레드 또는 프로세스 간 실행되는 순서를 정하기 위해, 상호배제를 달성하기 위해
	- 배리어 
		- 배리어가 있는 지점에 도달한 스레드는 시ㄹ행을 중단하고 다른 모든 스레드가 같은 배리에 도달하기를 기다린 다음 실행을 계속함
		- SPMD에 이용함
		- 모든 스레드가 barrier에 도달하면 넘어감
#### 데이터 레이스
	-	스레드를 돌릴 때 다른 쓰레드가 끼어드는 현상
	- 해결책은 mutual exclusion
#### Atomicity 와 Mutual Exclusion
	-	한 집합의 연산이 atomic 하다는 것
	- 한번에 하나의 thread만 들어가게 해줘야한다.
	- 그 실행 부분을 critical section이라고 한다.
#### Lock and Unlock
	-	Atomicity를 보장
#### Busy-Wait
#### Cache Coherence	
	-	Simultaneous Multithreading = Hyperthreading
	- Symmetric Multiprocessing -> 두 개 이상의 프로세서가 하나의 공유메모리에 연결됭ㅇ ㅣㅅ꼬 하나의 운영체제의 의 해제어
	- NUMA
		- 각 프로세스가 서로 다른 memory bank를 가진 경우
		- 프로세서는 자신의 localmempry를 더 빨리 접근할수있음
#### False Sharing
	- Invalidate할때 성능이 떨어진다
	- 캐시라인을 Invalidate한다. 
	- 하나의 캐시라인에 안 들어가게 해주면 된다.
	- 거짓 공유

#### 단일 프로세서의 캐시 코히어런스 문제
	-	I/O 장치가 DMA를 이용하여 CPU를 통하지 ㅇ낳고 바로 메모리에 쓸 때 코히어런스 문제 발생
	- 	캐시는 업데이트되지 않은 이전의 값을 가지고있음
#### 메모리 컨시스턴시
	-	Memory Consistency
		-	하나의 메모리가 아니라 여러개 의 메모리
		-	하나의 메모리는 캐시 코어레헌스
	-	Memory Location이랑 관련있다.
	-	Dependence는 한 Thread안에서 실행되는 것이다
	-	OpenCL의 Memory Consistency Model 이 다 있다. 
		-	싱크로라이제이션에만 있다.
	-	자바의 Memory COnsistency Model이 있다.
	


#### 프로세스
	- 실행되고 있는 컴퓨터 프로그램
	- 운영체제가 관리를 위해 붙인 이름
	- 자기 자신만의 주소 공간
	- 여러 개의 thread로 구성되어있다
	- Kernel process랑 User process로 나눠져있음
		- kernel process는 운영체제에서 돌리는 process, 아무나 못 쓴다
	- 프로세스끼리 통신할때는 MPI로 한다.
	- CPU는 여러 프로세스의 명령어를 처리하기 위해 한번에 한 프로세스씩 옮겨다닌다.
		- Round Robin방식으로 다닌다.
		- 이를 Concurrent Execution이라도 하며 Context Switiching이라고 한다.
			- Context는 PC(Program Counter)에서 저장되어 있는 값들이다.
![image](https://user-images.githubusercontent.com/14160977/29561221-a811db76-876f-11e7-8a49-9c8f89f2a9cc.png)

#### 프로세서 상태의 전이
	- Ready, Running, Blocked
	- Blocked는 Suspend하는 것이다. Running 하는 프로그램을 I/O 하드디스크에 access할 때 suspend 한다. 왜냐면 이 때 Running하는 애들은 놀기 때문이다.
	(더 찾아봐야할듯)
![image](https://user-images.githubusercontent.com/14160977/29561238-b9001fba-876f-11e7-87fc-8f92e69966b8.png)


#### Context Switching - 멀티태스킹의 핵심
	- Multitasking에 필수
	- 운영체제가 스레드나 프로세스의 상태를 저장하고 복구하는 과정
		- 운영체제에 의해 CPU에 스케줄링 될 때 이전에 실행이 중단된 지점부터 실행이 계속 됨
![image](https://user-images.githubusercontent.com/14160977/29561287-eb1e14d4-876f-11e7-881c-bb3aea02d22b.png)

#### Thread
	- CPU 코어에 스케줄 될 수 있는 최소 단위
	- Fetch-Decode-Execute 사이클 실행 단위
	- Stack, 프로그램 코드, PC, Register 등으로 이루어져있다.
		- Stack은 함수를 호출한다.
	-	멀티코어에서 OS는 각 코어를 하나의 프로세서로 취급을 한다.
	- Process를 이루는 가장 기본 단위이다.
![image](https://user-images.githubusercontent.com/14160977/29561221-a811db76-876f-11e7-8a49-9c8f89f2a9cc.png)

#### Thread 끼리는 어떻게 통신할까?
	- shared memory로 통신
	- 공유자원에 가한 변화는 다른 스레드가 감지 가능하다
	- 같은 장소의 메모리를 읽고 씀으로써 동기화와 통신이 가능하다
	- 디버깅이 힘듬
![image](https://user-images.githubusercontent.com/14160977/29561353-108522a8-8770-11e7-9c3d-da8658a55a44.png)

	
#### 멀티코어에서 프로세스와 스레드의 스케줄을 어떻게 해줄까
	- OS는 각 코어를 하나의 다른 프로세서로 취급
	- OS의 스케줄러는 여러 개의 스레드나 프로세서를 서로 다른 코어에 스케줄
![image](https://user-images.githubusercontent.com/14160977/29561370-26506fde-8770-11e7-9628-ba6b2b2fc458.png)

#### Data Dependence - 멀티태스킹에서 신경써야할 점들 
	- 서로 다른 연산 간의 실행순서
	- 병렬화는 실행순서가 없다
	- Flow Dependence -> True Dependence , Read after Write
	- Anti Dependence -> Write After Read, 둘이 바뀌면 큰일 난다. -> 제거가능
	- Output Dependence -> Write After Write, 둘이 바뀌면 큰일 남 -> 제거가능
	- Input Dependence -> Read After Read -> Don't Matter
	- Loop Dependence -> 제거 가능하지 않다, 병렬화 안됨
	- Write After Read 와 Write After Write은 변수 재명명으로 제거 가능할 수 있다고 한다.

#### 이런 Dependence를 따지면서 병렬화를 해줘야한다고 한다

![image](https://user-images.githubusercontent.com/14160977/29561396-3eafd448-8770-11e7-9a88-3be8718a6747.png)

#### 동기화 -> 멀티태스킹에서 중요한 순서 정해주는 요소
	- 동기화의 주된 이유 -> 스레드 또는 프로세스 간 실행되는 순서를 정하기 위해
	-  상호배제를 달성하기 위해
	- 배리어 
		- 배리어가 있는 지점에 도달한 스레드는 실행을 중단하고 다른 모든 스레드가 같은 배리에 도달하기를 기다린 다음 실행을 계속함
		- SPMD에 이용함 
		- 같은 함수를 동시에 실행할 때 흔하게 이용됨
		- 모든 스레드가 barrier에 도달하면 넘어감
![image](https://user-images.githubusercontent.com/14160977/29561411-4b49b6ec-8770-11e7-898f-726e5ff9e8a9.png)

#### 데이터 레이스 -> 스레드끼리 일어날 수 있는 문제점
	- 두 개 이상의 스레드가 같은 메모리 위치를 엑세스하고
	- 그 중 하나의 스레드가 쓰기를 하고
	- 그 메모리 위치를 엑세스 할 때 동기화 방법을 사용하여 보호하지 않을 때	
	- 엑세스 순서가 달라서 다른 결과가 나온다
![image](https://user-images.githubusercontent.com/14160977/29561454-6bcf0f84-8770-11e7-90e9-2015050162c9.png)

#### Atomicity 와 Mutual Exclusion -> 데이터 레이스를 해결해주는 해결책
	- 한 집합의 연산이 atomic 하다는 것 - 그 집합에 든 모든 연산이 다 실행되거나 하나도 실행되지 않는 것을 의미
	- 항상 많아야 하나의 스레드만 어떤 코드부분을 실행할 수 있을 때 그 코드부분을 상호배제적으로 실행된다고 함. 그렇게 실행된 부분을 critical section이라고 한다.
![image](https://user-images.githubusercontent.com/14160977/29561502-9e04f478-8770-11e7-8733-f80985c75950.png)

#### Lock and Unlock -> 데이터 레이스를 해결해주는 해결책
	- Atomicity를 보장하기 위해 사용
	-  Lock 변수는 두 개의 상태를 가짐
	- lock() , unlock() 

#### Lock 을 할 떄 생길 수 있는 문제점 ->Busy-Wait
	-   Busy waiting 문제(spin lock) - 프로세스가 lock을 기다리는 동안 계속 순환하면서 CPU를 점유하고 있는 문제 발생(자원 낭비)
Busy Waiting
       - While(true)로 인한 무한반복 체크 -> CPU 낭비
       - 해결책
![image](https://user-images.githubusercontent.com/14160977/29562014-a2014e4e-8772-11e7-8754-83f0c13eb319.png)


#### Cache Coherence 들어가기 앞서 여러가지 동종 멀티코어가 존재함
	- Simultaneous Multithreading = Hyperthreading이랑 같다.
	- Symmetric Multiprocessing -> 두 개 이상의 프로세서가 하나의 공유메모리에 연결되어 있고 하나의 운영체
           제의 의 해제어
	- NUMA
		- 각 프로세스가 서로 다른 memory bank를 가진 경우
		- 프로세서는 자신의 local mempry를 더 빨리 접근할수있음
![image](https://user-images.githubusercontent.com/14160977/29561754-b2c05d84-8771-11e7-9b98-a0322c36a611.png)

#### 공유메모리 병렬 프로그래밍 -> 멀티코어의 메모리를 다루는 프로그래밍
	- 스레드 이용
		- 서로 다른 스레드가 데이터를 공유
	- 스레드 간의 통신과 동기화는 각 스레드가 볼 수 있는 공유 메모리 내 어떤 위치를 쓰고 읽음으로써 이루어짐

#### Cache Coherence 정의 -> 병렬 프로그래밍에서 흔한 문제
	-  캐시는 메모리 레이턴시를 줄이기 위해 컴퓨터 시스템에서 필수적인 요소
	-  멀리프로세서 시스템에서 사유캐시(private cache)는 코히어런스 문제를 야기한다.
		- 한 변수의 값이 여러 개의 캐시에 존재
		- 캐시로 인해 한 프로세서가 쓴 값이 다른 프로세서에 보이지 않을 경우가 있음

#### False Sharing - Cache Coherence와 관련된 문제
	- Invalidate할때 성능이 떨어진다
	- 캐시라인을 Invalidate한다. 
	- 하나의 캐시라인에 안 들어가게 해주면 된다.
	- 거짓 공유
	- 더 자세한 설명 http://elky.tistory.com/318
캐싱의 기본은 지역성에 근거하는데요, 이는 프로그래밍단의 최적화에서도 유명한 80-20법칙과도 일맥상통하는 이야기죠.

지역성(locality)은 아래 추정에 근거합니다.
**1. 지금 읽힌 데이터는 이후에도 자주 사용될 가능성이 높다.
2. 지금 읽힌 데이터와 인접한 데이터는 이어서 사용될 가능성이 높다.**

이는 코드 실행시 스택 처리를 통해 얻게 되는 장점과 유사합니다.

단일 코어가 아닌 멀티 코어 CPU는 데이터를 읽어올때, 캐시 라인 (cache line)이란 단위로 읽어옵니다. 
캐시 라인이라 함은 지역성에 근거해 인접한 데이터를 미리 읽어옴으로써 속도향상을 노리는 것이지요.

**하지만 이는 장점이자 독이 되기도 합니다.**

멀티코어에서는 A스레드와 B스레드에서 인접 메모리를 접근할때, 캐시에 있던 내용을 메모리에 반영하려 시도합니다.
인접 메모리를 읽고 있는 상태이기에 병행 수행시 데이터의 유효성을 조금이라도 높이기 위해 메모리에 반영하는 과정에서 속도 저하가 발생하는 것이죠.

실제로 인접메모리일뿐 동시 접근이 일어나지 않는 코드라고 할지언정, 해당 코드가 어떻게 작성되었는지는 중요치 않습니다. 
캐시 라인은 코드의 작성 여부까지 판단하고 동작하지 않기 때문에 (그렇게 할 수 가 없기에), **인접 메모리 접근만으로도 성능 손해를 **보면서라도 데이터의 유효성을 높이고자 하는 판단을 내릴 수 밖에 없습니다.

convoying (무분별한 lock의 사용으로 멀티 스레드를 활용하지 못하고, 한개 스레드 동작시 다른 스레드들은 그 스레드가 unlock 할때 까지 대기 해야만 하는 상황) 보다야 낫겠지만, 멀티 코어가 일반화 되면서 이를 얼마나 잘 활용하는가가 화두가 되고 있는 이 시점에 메모리 거짓 공유로 인한 속도 저하는 반드시 염두에 두어야 하는 이슈입니다.

#### 메모리 컨시스턴시 -> 메모리 병렬 프로그래밍에서 지키는 약속
	- 한 스레드에 의한 메모리 업데이트를 언제 다른 스레드가 볼 수 있나
	- 두 개 이상의 스레드가 있을 때 각 메모리 연산의 실행순서에 대한 제약조건을 명시하는 것
	
![image](https://user-images.githubusercontent.com/14160977/29561802-d3edc514-8771-11e7-823c-4db080475dfa.png)


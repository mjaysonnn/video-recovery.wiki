#### OpenCL
	- 디바이스 별로 다른 프로그래밍 방법이 존재하다보니 개발 및 유지 보수의 어려움이 있습니다.
	- 그래서 Open Computing Language라는 이종 플랫폼을 위한 표준 병렬 프로그래밍 모델이 나왔습니다. 다양한 아키텍쳐의 디바이스를 위해 프로그래밍이 가능합니다.
	- 저작권료를 지불하지 않아도 되는 공개 표준이고 다양한 회사들과 연구 기관에서 표준 개발에 참여를 하고 있습니다.
![image](https://user-images.githubusercontent.com/14160977/29565998-29ecfa3c-8783-11e7-93d3-484c3b404e05.png)
![image](https://user-images.githubusercontent.com/14160977/29567509-6ebccb4c-8788-11e7-9ee9-6c5a00b8bb96.png)

#### OpenCL의 특징
	- 데이터/태스크 병렬 프로그래밍 모델을 지원합니다. 주로 데이터 병렬 프로그래밍 모델이라고 보면 됩니다.
	- C99 기반의 언어이고
	- 한번 작성하면 다른 디바이스에서 쉽게 실행 가능입니다.
	- 그런데 코드를 작성하기가 어렵습니다.
![image](https://user-images.githubusercontent.com/14160977/29566022-3e0ce734-8783-11e7-9459-4ab4ed47be2d.png)

#### OpenCL의 한계
	- 어딜가나 그렇지만 성능 이식성의 부재가 있습니다.
	- 프로그래밍이 겁나 어려움
	- 단일 OS내의 디바이스들만 프로그래밍 가능합니다.

#### CUDA - 다른 병렬 프로그래밍 모델
	- 다른 병렬 프로그래밍 모델로는 CUDA라고 Compute Unified Device Architecture이라고 있습니다
	- NVIDIA에서 만든 GPU 병렬 프로그래밍 모델입니다.
	- OpenCL과 비슷해서 하나만 배우면 나머지 하나는 쉽게 배울 수 있습니다.
![image](https://user-images.githubusercontent.com/14160977/29566032-48d95260-8783-11e7-8dd8-d4d20530d89e.png)

####  OpenMP 4.0 & OpenACC
	- 컴파일러 지시어(directive)를 이용한 병렬 프로그래밍 모델입니다.
	- C, C++, Fortran을 지원합니다.
	- 컴파일러가 병렬 영역을 GPU와 같은 가속기에서 실행시키는 코드 생성을 합니다.
	- 단점은 프로그래밍은 쉽지만 고성능을 얻기는 어렵습니다.
	
![image](https://user-images.githubusercontent.com/14160977/29566044-51960678-8783-11e7-9e10-09e09dc3602e.png)

#### OpenCL의 아이디어
	- SPMD(Single Program, Multiple Data)
	- 같은 커널 코드를 다른 데이터 아이템에 동시에 실행하는것 입니다.
	- 여러 커널 인스턴스가 각각 다른 ID를 가지는 것입니다.
	- 데이터 병렬성을 활용합니다.
	- 순차적 코드에 비해 OpenCL 코드는 많이 복잡해집니다.
![image](https://user-images.githubusercontent.com/14160977/29566052-61c8b9e6-8783-11e7-9e26-853c057ce544.png)

![1503400536605](https://user-images.githubusercontent.com/14160977/29566282-42d56844-8784-11e7-886d-946420b3bb6b.jpg)

#### OpenCL의 구성
	- 크게 플랫폼이랑 내용으로 되어있습니다.
	- OpenCL 프레임워크 - 플랫폼
		- OpenCL 애플리케이션을 개발하고 실행하기 위한 소프트웨어 시스템입니다.
		- 플랫폼은 플랫폼 레이어 + 런타임 + 컴파일러 로 구성되어있습니다.
	- 내용
		- OpenCL 아키텍쳐 - 플랫폼 모델, 실행 모델, 메모리 모델
		- OpenCL API 함수
		- OpenCL C 언어 명세
	- 정리하자면 특정 platform상에서 memory나 kernel과 관련된 command들을 command queue로 보내서 해당 device에서 실행해주는 구조로 되어있다.
![image](https://user-images.githubusercontent.com/14160977/29566090-8045a640-8783-11e7-988d-2275a8bd02ae.png)

![1503407013637](https://user-images.githubusercontent.com/14160977/29567552-8e6bb016-8788-11e7-8e8e-86bdc2f4864a.jpg)


##### OpenCL의 구성요소인 플랫폼
	- 시스템에 여러 밴더의 OpenCL 프레임워크가 설치되어 있으면, 플랫폼도 여러 개입니다.
	- AMD OpenCl, Intel OpenCL, NVIDIA OpenCL이 밴더라고 보면됩니다.
	- 플랫폼 = 호스트(host) + 하나 이상의 device입니다.
	- 대부분 host는 CPU
	- 디바이스는 멀티코어 CPU, GPU, Xeon Phi, FPGA

![1503407015838](https://user-images.githubusercontent.com/14160977/29567570-97c44448-8788-11e7-9ba7-36153899e950.jpg)

#### 플랫폼에 있는 글로벌 메모리 & 컨스턴트 메모리
	- 디바이스마다 하나씩 있어서, 해당 디바이스 안에서 접근 가능합니다
	- 디바이스는 Constant Memory를 읽을수만 있다고합니다.(Read-Only, 잘 안쓴다고합니다)
	- 디바이스에서는 호스트 메모리(메인 메모리에 접근 할수가 없습니다.)
	- 그러나 호스트에서는 글로벌 메모리와 Constant Memory에 읽기 쓰기가 가능합니다.
	- 호스트에서 메인 메모리와 Global, Constant Memory 사이의 데이터 복사를 담당한다고 보면 됩니다.
	
![1503407019325](https://user-images.githubusercontent.com/14160977/29567578-a44e2b84-8788-11e7-8ab3-00543eb7f020.jpg)

#### 디바이스의 구조
	- 디바이스는 하나 이상의 CU(Computing Unit)으로 구성되어있습니다.
	- Computing Unit마다 로컬 메모리가 하나씩 있고 해당 CU 안에서만 접근 가능합니다
	- 헷갈리면 안되는게 Global , Constant Memory는 모든 CU가 공유합니다
	- 호스트에서는 절대 접근 못합니다.  Global, Constant Memory에만 접근 가능합니다.
![image](https://user-images.githubusercontent.com/14160977/29566113-948c1544-8783-11e7-8c46-6ac1d1b221d8.png)


(그림)
#### Computing Unit의 구조
	- CU는 하나 이상의 Processing Element(PE)로 구성합니다
	- PE가 실제로 코드를 실행하면서 계산을 실행합니다.
	- PE는 PE마다 Private Memory를 하나씩 있습니다
	- 해당 PE에서만 접근 가능합니다
	- 정리해보자면 로컬 메모리는 한 Computing Unit 안의 모든 Processing Element가 공유 할수 있고 해당 Processing Element만 Private Memory에 접근 가능합니다.

![1503407025424](https://user-images.githubusercontent.com/14160977/29567593-b99eb3b4-8788-11e7-9f6f-510ae471a921.jpg)


#### OpenCL 플랫폼 모델



#### OpenCl 애플리케이션
	- 호스트 프로그램 + OpenCL 프로그램입니다
	- OpenCl 프로그램은 여러 커널으로 이루어져 있고 디바이스에서 실행됩니다.	

	- 호스트 프로그램
		-  호스트 프로세서에서 실행됩니다.
		- 일반적인 프로그래밍 언어로 작성하고( C, Python등등)
		- OpenCL API 함수를 사용해 디바이스를 관리합니다.	
	
	-	커널(Kernel)
		- OpenCL 언어로 작성되어있습니다.
		- 디바이스에서 실행되는 코드의 기본단위가 커널입니다.
		- 많은 인스턴스가 동시에 디바이스에서 실행됩니다.
		
	-	호스트 프로그램과 커널은 병렬로 실행 가능해서 여러 디바이스를 동시에 사용할 수 있다.

![20170822_214851](https://user-images.githubusercontent.com/14160977/29567630-d845dff4-8788-11e7-8d4f-79eba8a9a538.jpg)
![20170822_214855](https://user-images.githubusercontent.com/14160977/29567639-db5a5152-8788-11e7-87d7-29bf07850483.jpg)

#### OpenCL C
	- 커널 작성을 위한 프로그래밍 언어입니다.
	- ISO C99 기반입니다.
	- 특징이 표준 헤더파일도 없고 함수포인터도 없고 재귀함수도 없습니다.
	- 벡터 타입, 이미지 타입, 주소 공간 qualifer(global,constant,private,local), 동기화 , 많은 built-in 함수가 있습니다.
	- SPMD 를 이용합니다
		- 같은 코드를 다른 데이터 아이템에 동시에 실행합니다.


#### 커널 실행
	- 호스트 프로그램에서 커널을 실행시킬 때 N-차원의 인덱스 공간을 지정합니다. 1차원이나 2차원이나 3차원으로

	-	워크-아이템
		- 인덱스 공가의 각 점마다 커널 인스턴스가 하나씩 실행되는데 하나하나를 워크 아이템이라고 합니다. 
		- 커널 함수 안에서 OpenCL C의 Built-in 함수인 get-global-id 를 사용하여 인덱스 공간에서의 워크-아이템 ID를 얻어올 수 있습니다.
	-	워크-그룹(work-group)
		- 여러 워크-아이템들이 워크-그룹 단위로 묶여있습니다.
		- 모든 워크-그룹의 크기는 동일합니다
		- 묶여있는 이뉴는 하나의 워크-그룹이 하나의 CU에서 실행되기 때문입니다
		- Work-Group 안의 Work-item들이 Computing Unit 안의 여러 Processing Element에서 나뉘어 실행되기 때문입니다
		- 같은 Work-Group 안의 Work-item들은 Local Memory들을 공유합니다(아까 배운 것처럼)
		- Work-Group의 크기가 성능에 큰 영향을 미칩니다.
![20170822_214903](https://user-images.githubusercontent.com/14160977/29567668-e89c4dc0-8788-11e7-84fd-6f368acbaf6b.jpg)
![20170822_214905](https://user-images.githubusercontent.com/14160977/29567678-ecbb212e-8788-11e7-8626-c80f263bdfb2.jpg)
![20170822_214907](https://user-images.githubusercontent.com/14160977/29567688-f0755fc8-8788-11e7-9672-3145b1ce3118.jpg)

#### 데이터 병렬 프로그래밍 모델
	- 한 work-item 이 하나의 데이터를 처리한다고 보면됩니다.
	- 인덱스 공간은 work-item과 data의 매핑을 결정합니다
	-  태스크 병렬 프로그래밍 모델은 잘 쓰지않습니다.
### OpenCL 애플리케이션 실행 과정
![20170822_214914](https://user-images.githubusercontent.com/14160977/29567738-1241dbcc-8789-11e7-8995-a33e84807923.jpg)

#### 커널 코드 실행에 필요한 객체 생성 - 1st Context 
	- 커널이 실행되려면 커널이 실행되는 환경인 Context가 있어야합니다.
	- Context	
		- 커널이 실행되는 환경
		- 다른 객체들을 관리하기 위한 최상위 객체입니다
		- 컨테스트 단위로 커맨드 간 동기화 및 메모리 관리를 수행합니다.
![20170822_214918](https://user-images.githubusercontent.com/14160977/29567742-1809f31e-8789-11e7-9056-11c19050e905.jpg)

#### 커널 코드 실행에 필요한 객체 생성 - 2nd Command Queue
	- 디바이스에 커맨드(커널 실행, 데이터 전송, 동기화)를 보내기 위해 필요하다다
	- 호스트 프로그램이 Command Queue에  커맨드를 넣으면, OpenCL 프레임워크의 런타임 시스템에서 이것을 뺴내어 실행합니다.(이걸 Issue라고 합니다)
![20170822_214954](https://user-images.githubusercontent.com/14160977/29567941-b9f4f5fc-8789-11e7-9137-3ce339b84678.jpg)

#### 커널 코드 실행에 필요한 객체 생성 - 3rd OpenCL 프로그램 컴파일
	- 프로그램 오브젝트와 커널 오브젝트가 필요하다
		- OpenCL 프로그램의 바이너리가 필요하다
			-Intermediate Result 일수도 있고 미리 컴파일 될수도 있다
		-	대부분 실행 중에 컴파일을 하는 경우가 많다
			- 왜냐면 아직까지 디바이스 간 바이너리 호환성이 지원되지 않기 때문이다.

#### 커널 코드 실행에 필요한 객체 생성 - 4th 메모리 오브젝트 생성
	-	디바이스의 Global Memory 혹은 Constant Memory에 공간을 할당하고 데이터를 저장하기 위해 필요하다
	- 호스트 프로그램에서 메모리 오브젝트에 데이터를 일고 쓸 수 있다.
		- 이런 읽고 쓰는 행위는 메모리 전송 커맨드를 커맨드-큐에 enqueue한다고 한다.
		- 커널 함수에서 메모리 오브젝트를 인자로 받을 수 있습니다.
	- 버퍼 오브젝트도 생성합니다. 일반적인 배열과 동일합니다
	- 이미지 오브젝트도 있도 만든다고 합니다.

#### OpenCL의 구성요소인 OpenCL 프레임워크 세부 구조
	- 플랫폼 레이어 - 호스트와 하나 이상의 디바이스로 이루어진 플랫폼 제공
	- 런타임
		- 호스트 프로그램에서 OpenCL API함수를 사용할수 있도록 해준다.
		- 각종 객체를 생성,관리하고 , 커맨드-큐에 들어온 커맨드들을 처리하게 해줍니다.
	- OpenCL C 컴파일러
		- OpenCL 프로그램 소스 코드로부터 디바이스에서 실행될 바이너를 생성합니다.
		- 호스트 프로그램에서 프로그램 객체를 만들고 빌드할 때 불린다.

#### OpenCL 프레임워크의 세부 구조 중 하나인 OpenCL 런타임	
	- 호스트 프로그램이 커맨드-큐에 kernel 실행 명령을 넣는다
	- 그러면 OpenCL 런타임이 큐에 든 kernel 커맨드를 꺼내어 타켓 디바이스에 이슈 해준다.
	- 런타임이 Work-Group을 디바이스 내의 Computing Unit으로 분배한다.

#### GPU의 구조
	-	다수의 ALU가 하나의 명령어 스트림을 동시에 실행한다.
	- 스트리밍 멀티프로세서 (Streaming Multiprocessor, SM).
	- NVIDIA GPU 의 경우 32개 쓰레드(Warp)가 같은 명령어를 실행한다.
	- GPU의 전체구조는 여러개의 SM(Streaming Multiprocessor)로 되어있다. 
	- SM은 여러개의 Streaming Processor로 되어있다. 
	- SM 아래에는 L2 Cache가 있고 그 아래 Global Memory가 있다. L2 Cache는 Global Memory의 Buffer라고 보면된다.
	

![20170822_214949](https://user-images.githubusercontent.com/14160977/29567797-3de43ce8-8789-11e7-9eaa-2556f9545343.jpg)
e95919fac8b.jpg)

#### GPU와 OpenCL 플랫폼 모델을 비교해보면

| GPU | OpenCl 플랫폼 |
| :---: | :---: |
| Streaming Multiprocessor | Compute Unit |
| SM안의 ALU | Processing Element |
| GPU 메모리 | Global, Constant Memory |
| SM 안의 shared memory | local |
| SM 안의 context | private memory |
| SM 안에서 warp 단위로 실행됨 | work-item이 32--64개씩 실행됨 |
![20170822_214954](https://user-images.githubusercontent.com/14160977/29567836-5b61bca0-8789-11e7-9d74-649be5e47c8d.jpg)

#### CPU와  OpenCL 플랫폼 모델
	- 각 코어가 하나의 CU가 된다

![20170822_214958](https://user-images.githubusercontent.com/14160977/29567987-e221e238-8789-11e7-9797-bda1e2263734.jpg)


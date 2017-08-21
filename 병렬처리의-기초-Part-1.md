Welcome to the video-recovery wiki!
### 병렬처리의 기초 1

#### 컴퓨터의 성능요구 및 기술이전 동향
    - 전세계적으로 2020년경에 Exa-scale(1018 flops)의 슈퍼컴퓨터가 나올 것으로 예상
    
    - 새로운 프로세서 및 소프트웨어 기술의 개발을 필요로 한다.
     
    - 우리나라에는 자기만의 기술이 없다.
    
    - 예로 들수 있는게 iPhone Shock이다.
    
    - Apple에서는 하드웨어, 소프트웨어를 하나로 합친 iPhone이 나왔는데 우리 나라는 그런게 없다.

![a06313b7-db2f-450c-a33d-0fb05929aa62](https://user-images.githubusercontent.com/14160977/29527253-3fad9d5a-86d3-11e7-86e5-f329fe106c0d.png)

#### Moore의 법칙
    - 무어의 법칙 (영어: Moore's law)은 반도체 집적회로의 성능이 24개월마다 2배로 증가한다는 법칙이다. 경험적인 관찰에 바탕을 두고 있다. 인텔의 공동 설립자인 고든 무어가 1965년에 내 놓은 것이다.
    
    - Die 당 집적된 트랜지스터의 개수는 거의 2년에 2배씩 증가하지만 이제 곧 못올린다.
    
    - 트랜지스터가 많아질수록 새로운 하드웨어를 많이 만들어낼 수 있다.
    
    - 그러나 이제 트랜지스터의 개수는 못 올린다, 그래서 프로세서 자체적으로 성능을 올려야한다.
![baa8bdea-2368-4031-baa4-a867ee549c3b](https://user-images.githubusercontent.com/14160977/29527298-6171a512-86d3-11e7-9cf2-0c1f4a744960.png)

#### CPU의 전력 소모와 전력장벽
    - CPU의 전력소모는 Core Clock Frequency(Clock Rate)에 비례한다
    
    - The clock rate typically refers to the frequency at which a chip like a central processing unit (CPU), one core of a multi-core processor, is running and is used as an indicator of the processor's speed. 
    
    - Clock Rate는 또한 열 발산에 비례한다.
    
    - CPU의 클락 주파수가 증가하면 전력소모와 열 발산도 증가합니다.
    
    - Mobile Device의경우 Batter LIfe도 문제입니다. 이런 현상을 전력장벽이라고 합니다.
    
    - 해결책이 MultiCore(멀티코어입니다.)
![008510ed-c410-4935-bce8-44832db25c2e](https://user-images.githubusercontent.com/14160977/29527307-695ba390-86d3-11e7-9243-aa47df7676c5.png)

#### Instruction Level Paralleism
    - 클락 프리퀀시를 높이는 방법도 성능을 올릴 수 있지만
    
    - ILP도 하나의 방법이 될수있다.
    
    - 그래도 동시에 실행될 수 있는 인스트럭션이 많지는 않다.
![ede61841-648e-412e-b832-96357dc17779](https://user-images.githubusercontent.com/14160977/29527312-6ef3119e-86d3-11e7-82d1-00b8efcc4e6d.png)

####  멀티코어
    - 두 개 이상의 독립적인 프로세서를 담고 있는 칩을 멀티코어라고 하고 코어의 개수가 8개 이상이면 매니코어라고 부릅니다.
    
    - 전력장벽과 ILP 장벽의 해결책이 될수 있습니다.
    
    - 종류로는 Tegra, intel Xeon PHi 등등이 있습니다.
#### 멀티코어 종류
##### 동종 멀티코어 
        - 여러 개의 같은 종류의 코어가 하나의 칩 안에 존재하는 시스템
        
        - (Intel Xeon, AMD Opteron)
        
        - Intel Xeon Phi - 60개 이상의 x86코어가 한개의 칩에 들어감(x86-인텔이 개발한 마이크로 프로세서 계열, 명령어 집합 구조) , 물론 이종 시스템의 가속기로도 사용되거나 , CPU로도 사용
        
<img width="894" alt="c8f434bf-6b29-4b03-9e0b-776ef6d7b142" src="https://user-images.githubusercontent.com/14160977/29527354-96644608-86d3-11e7-83a3-c979dbfda296.png">


#### 이종 컴퓨터 시스템 
        - 두 가지 이상의 서로 다른 종류의 프로세서를 가진 컴퓨터 시스템
        
        - CPU , FPGA, GPU, Nvidia Tegra, Intel Xeoh Phi Processors
        
        - 고성능 달성이 쉽고 전력효율이 좋다.
        
        - 이종성이라는게 여러 의미를 가질수 있습니다. ISA, 계산 능력, 전력 소모, 메모리 계층 구조, 마이크로아키텍처
        
        - 대표적인 시스템이 CPU(자원 관리, 범용 프로세서) + GPU (계산전용입니다.)
        
        - intel i7도 이종 멀티코어입니다. 서로 다른 프로세서를 가지고있기 때문
        
        - Mobile에서도 쓰이는 NVIDIA Tegra도 이종 컴퓨터 시스템
![3deb980e-8a6e-4229-b568-43442f43aa29](https://user-images.githubusercontent.com/14160977/29527372-a2fed3d8-86d3-11e7-9d03-cc8ab83e60f6.png)

#### 가속기(Accelerator)
    - 특정한 작업을 범용 CPU보다 더 빨리 처리할 수 있는 프로세서입니다.
    
    - AMD GPU, Intel Xeon Phi Coprocessor, NVIDIA GPU 등이 있습니다.
    
    - GPGPU
        - GPGPU(General-Purpose computing on Graphics Processing Units, GPU 상의 범용 계산)는 일반적으로 컴퓨터 그래픽스를 위한 계산만 맡았던 그래픽 처리 장치(GPU)를, 전통적으로 중앙 처리 장치(CPU)가 맡았던 응용 프로그램들의 계산에 사용하는 기술이다.
        
        - GPU랑 Host Processor끼리 PCI-E bus에 의행 통신합니다.
       
![c1ef97fc-0ea1-482d-8e70-ee235e31c97d](https://user-images.githubusercontent.com/14160977/29527377-a95b2cfe-86d3-11e7-9420-a4df11843acc.png)

#### GPU의 구조
    - 수 천 개의 간단한 코어(scalar processor)가 하나의 GPU에 들어있습니다.
    
    - 처음에 이미지를 처리할때는 하나의 sp가 하나의 pixel을 병렬적으로 처리했습니다.
    
    - 나중에 이걸 범용적으로 써보자고 나온게 **GPGPU**입니다.
<img width="643" alt="14c83605-ac03-4925-86cf-fe1df6e1b3d9" src="https://user-images.githubusercontent.com/14160977/29527383-ae3d7c5e-86d3-11e7-93c9-de1c39b79372.png">

    
#### Amdahl의 법칙
    - 병렬성에서 중요한 법칙
![1503318147184](https://user-images.githubusercontent.com/14160977/29527394-b62aaaa4-86d3-11e7-88ea-9c6f87c13b30.jpg)
<img width="1007" alt="8fa41065-b421-4204-95f8-10da11ea2661" src="https://user-images.githubusercontent.com/14160977/29527397-b7ef5f2e-86d3-11e7-8dc5-381d183dbd48.png">

#### 이종시스템이 좋은 이유
	- 비슷한 가격에 2배로 빠른 성능을 낼 수 있기 때문입니다. 
	
	- 또한 동종 시스템에 비해 전력 소모를 많이 줄일수 있습니다.
	
	- 슈퍼컴퓨터의 성능 순위를 매기는 Top500에서 이종 시스템의 비율이 높아지고 있고 슈퍼 컴퓨터의 전력효율 순위를 매기는 Green 500에서 최상의 시스템은 모두 이종 시스템입니다.
	
	- Deep Learning도 GPGPU때문에(하드웨어 발전 때문에) 이루어진 것입니다.
![f4116b84-e805-47a2-8bbc-d52021dc1625](https://user-images.githubusercontent.com/14160977/29527404-bf36dc76-86d3-11e7-9ff9-1c98abd03a37.png)


#### FPGA
	- Microsoft Research에서 검색 엔진을 가속화하기 위핸 만든 시스템
	
	- http://www.ni.com/white-paper/6984/ko/
	
	- 최고 레벨에 있는 FPGA는 재프로그래밍 가능한 실리콘 칩입니다. 미리 구축된 로직 블록 및 프로그래밍 가능한 라우팅 리소스가 있어 브레드보드 또는 남땝 인두를 사용할 필요 없이 맞춤 하드웨어 기능 실행을 위한 칩을 구성할 수 있습니다. 소프트웨어에서 디지털 연산 태스크를 개발한 후, 컴포넌트 와이어링 방식에 관한 정보를 포함한 구성 파일 또는 비트 스트림에 컴파일합니다. 또한 FPGA는 완벽하게 재구성 가능하며 다른 회로 구성을 재컴파일하면 즉각 새로운 “특성”을 지니게 됩니다. 과거에는 디지털 하드웨어 설계에 깊은 지식이 있는 엔지니어들만이 FPGA 기술을 사용할 수 있었습니다. 그러나 하이 레벨의 디자인 툴 도입으로 그래픽 기반 블록 다이어그램 또는 ANSI C 코드를 디지털 하드웨어 회로로 변환하는 새로운 기술이 소개되면서 FPGA 프로그래밍의 방식을 변화시켰습니다.
	-  FPGA를 통해 GPU보다 3배 좋은 전력 효율을 낸다고 합니다

![0d8e3146-c04b-4627-97ef-0e5e8311f8f1](https://user-images.githubusercontent.com/14160977/29527406-c825318e-86d3-11e7-86f5-dc4475168908.png)

#### 멀티코어 병렬 프로그래밍
	- 멀티코어 프로그래밍을 할때 생각해야할 건
	
	- 하나의 Core를 해도 될 정도로 일의 양이 적으면 오히려 더 느려지고(Paralleization Overhead) 
	
	-  HW를 통해가 아니라 SW를 잘 다듬에서 FLOPs를 올려줘야한다는 것이다.
	
	- 병렬성을 효율적으로 이용하는 소프트웨어를 어떻게  쉽게 만드는가가 제일 화두이다.
	
	- 고성능과 쉬운 프로그래밍을 동시에 달성하는 것이 중요하다
![ad14b655-7ddb-474d-af3c-9887f19cc5ef](https://user-images.githubusercontent.com/14160977/29527411-ccdd4ef0-86d3-11e7-8ed7-29bf1b4e65a1.png)

#### 병렬 프로그래밍 모델의 종류
	- Memory 쪽으로
		
		- OpenMP
		
		- PThreads
	
	- Message passing 쪽으로
		
		- MPI
	
	- 가속기 프로그래밍 
		
		- OpenCL
		
		- CUDA
		
		- OpenMP

![8f27fd8e-2d0c-4aae-8f91-65b9fa617546](https://user-images.githubusercontent.com/14160977/29527427-d1eeca90-86d3-11e7-8c96-dd385a1299e2.png)

#### CPU의 원리

##### CPU의 구성요소
	- 1. 입력장치
	
	- 2.출력장치
	
	- 3. 주기억장치 ( Main Memory)
    프로그램과 데이터를 모두 저장
    
    - 4. 중앙처리장치
    제어장치 + ALU(산술 연산 장치)
![43152814-4a36-4bc1-92b3-5bafe409d8d2](https://user-images.githubusercontent.com/14160977/29527434-d7e5d862-86d3-11e7-8db0-3cbf687f9c4f.png)

#### Machine Code
	- 컴퓨터가 실제로 읽고 해석하고 실행하는 프로그램
	
	- CPU는 프로그램에 든 머신 인스트럭션을 실행합니다. 

##### 아까 말한 CPU구성요소 별로 보면
	- 중앙처리장치
		- ALU는 산술연산과 논리연산을 처리

	- 제어장치
		-  주기억장치에서 인스트럭션을 차례대로 가져와서 해석하고 실행한다.( fetch decode execute)
	
	-	다음에 가져올 인스트럭션의 주소는 CPU 내 레지스터인 프로그램 카운터에 저장되어 있다.

#### 인스트럭션 사이클
    - Fetch Decode Execute 사이클

    - 컴퓨터가 꺼질 때까지 반복한다.
![b57abbd8-4c4a-4e9b-9052-0f9b7de6dbbb](https://user-images.githubusercontent.com/14160977/29527465-eebba440-86d3-11e7-9dd2-2a63544a107c.png)

#### 파이프라이닝( Pipelining)
	- 하드웨어 테크닉으로 인스트럭션을 처리하는 throughput을 증가시키는 방법이다.

	- 3개의 스테이지로 구성되어있다.
	
	- 1. IF -> Instruction Fetch
	
	- 2. ID -> Decode 
	
	- 3. EX -> 실행

	- 각 스테이지는 독립적으로 동작한다.
![0da639f0-1541-40e6-a46c-47ee814a3fc5](https://user-images.githubusercontent.com/14160977/29527471-f38fdc7a-86d3-11e7-94a3-3d9638fb0244.png)


####  인스트럭션 파이프라인

	- 명령어 파이프라인(instruction pipeline)은 명령어를 읽어 순차적으로 실행하는 프로세서에 적용되는 기술로, 한 번에 하나의 명령어만 실행하는 것이 아니라 하나의 명령어가 실행되는 도중에 다른 명령어 실행을 시작하는 식으로 동시에 여러 개의 명령어를 실행하는 기법이다.

	- 이런 경우 각 인스트럭션이 실행을 끝래면 5사이클이 걸린다고 보면 됨
![b626b083-c161-4597-85e4-de6aa58f1665](https://user-images.githubusercontent.com/14160977/29527490-053e7d96-86d4-11e7-91bc-477ab1db776e.png)


#### In-Order 실행

	- 보통 여라 가지 종류의 Functional Unit이 CPU 내에 존재한다. 정수, 부동소수점, load/store 

	- 처음에 Instruction Fetch 하고 Decode하고 Execute할때 

	- 피연산자가 사용 가능하면 인스트럭션에 맞는 functional unit으로 보내어 실행한다 그렇지 않으면 피연산자가 사용 가능할때 까지 기다린다. 그리고 마지막에 연산의 결과 값이 레지스터에 쓰인다.


#### Out-of-order execution -비순차적 처리 프로세서
	- 비순차적 명령어 처리(Out-of-order execution, 줄여서 OoOE) 또는 비순차적 실행은 고성능 마이크로프로세서가 특정한 종류의 지연으로 인해 낭비될 수 있는 명령 사이클을 이용하는 패러다임이다. 명령 실행 효율을 높이기 위해 순서에 따라 처리하지 않는 기법이며 수많은 프로세서가 채용하고 있다.
	-	새로운 패러다임은 명령어와 실행 결과를 일시적으로 모아 두는 장소를 만들어 명령어 실행 과정을 다음과 같이 나눈다.
	- 1. 명령어를 읽어들인다.
	- 2. 명령어 대기열(Reservation Station)에 명령어를 배치한다. 또, 리오더 버퍼(Reorder buffer)에도 할당한다.
	- 3. 대기열에 있는 명령어들은 자신의 피연산자(operand)가 완료가 되는지(피연산자가 사용 가능한지) 계속 명령어 완료 결과를 엿듣는다.
	- 4. 피연산자가 모두 완료되면 이 명령어는 비로소 실행이 될 수 있고, 연산 장치(execution unit)에 필요한 장치를 요구한다.
	- 5. 필요한 장치를 받으면 대기열에서 빠지고 실행이 된다(리오더 버퍼에는 계속 남아있어야 한다).
	- 6. 실행을 마치면 이 결과를 대기열에서 기다리는 명령에들에게 뿌린다(broadcasting).
	- 7. 리오더 버퍼에 자신이 완료되었다고 표시한다. 만약 리오더 버퍼에서 자신이 가장 오래된 명령어라면 비로소 자신의 연산 결과(레지스터 혹은 메모리 결과)를 반영(commit)한다.

	-	비순차 프로세서에서 유의해야할 점은 명령어 인출 단계와 맨 마지막 명령어 완료 단계는 반드시 순차적으로 이루어진다는 점이다. 이것은 프로그래머와의 약속이다. 명령어가 뒤죽박죽 완료된다면 프로그래머가 작업하기에 매우 어려울 것이다. 명령어 완료를 순차적으로 하기 위해 필요한 장치가 리오더 버퍼이다.

##### Superscalar CPU

	- Out Of Order 에 여러 개의 인스트럭션을 동시에 fetch하는 방법이다.

	- ILP + Out Of Order




#### 병렬성(Parallelism)

	- 1. 인스트럭션 레벨 병렬성
	- 2. 태스크 병렬성
	- 3. 데이터 병렬성

	-	1 인스트럭션 레벨 병렬성(ILP)

	-	2 태스크 병렬성

	    - 다른 종류의 태스크를 동시에 실행한다.
		- 응용 프로그램을 여러 개의 병렬 태스크( 예를 들어 C function)으로 나눔
  
![577098bf-f0b1-4e68-aa5e-12aa6b4efce9](https://user-images.githubusercontent.com/14160977/29527784-ce9c8af2-86d4-11e7-95e9-55b6cf0a231c.png)


	-	3 데이터 병렬성(제일 성공적) - Dependency가 없을 때 가능하다

	    - 같은 연산을 다른 데이터 아이템에 동시 적용
		- 데이터가 많을 수록 병렬성도 증가한다
		- 루프 레벨 병렬성으로도 알려짐
![7222b44e-4226-4818-b64d-eb21fed79f06](https://user-images.githubusercontent.com/14160977/29527517-19c5da8e-86d4-11e7-987d-741690d745ea.png)
![68cc7450-9528-4d79-b146-a699e583c868](https://user-images.githubusercontent.com/14160977/29527523-1d161816-86d4-11e7-974d-08d5f92f0fb6.png)

#### SIMD 
	-	CPU x86이 이런걸 쓴다

	- 데이터 병렬성이랑 비슷하다

	- Single Instruction, Multiple Data

	- 한 개의 인스트럭션 또는 한 개의 인스트럭션을 복사한 여러 개의 인스트럭션이 같은 연산을 타입과 크기과 같은 여러 개의 다른 데이터 아이템에 동시에 적용하는 방법이다.

	- 하나의 명령어로 여러 개의 값을 동시에 계산하는 방식이다.

	- 한 개의 프로그램 카운터만 쓰인다

	- 계산보단 모바일에서 멀티미디어 처리할때 쓴다고 한다.


<img width="251" alt="87fe3ca7-7a3e-44aa-99c9-6fe07e6e5c2d" src="https://user-images.githubusercontent.com/14160977/29527539-25887796-86d4-11e7-97da-e94156755f08.png">

#### SPMD
    - Single Program, Multiple Data
    - 위의 IPMD랑 비슷하다


#### CPU의 기본 단위는 Vector이고 GPU의 기본단위는 sp(scalar processor)이다


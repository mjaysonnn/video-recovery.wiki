#### [천둥](http://chundoong.snu.ac.kr/)
#### [웹 인터페이스](http://thor.snu.ac.kr:8080/)
    - abc 프로젝트에 도움이 될 수 있을꺼같아서 정리
    - 이종 슈퍼컴퓨터입니다. Green500 안에 들었고 40여개의 국가에서 쓰고있습니다.

#### 천둥 시스템 구성
    - 총 CPU 개수 104개 , 832코어
    - GPU 208개

#### 프로그램 실행
    -    thor를 통해 계산 노드에서 프로그램 실행 가능합니다
    -    작업추가하는 방법

    - a라는 소스 파일을 만들고 작업을 추가하면 이렇게 큐에 추가됬다고 뜹니다.
![image](https://user-images.githubusercontent.com/14160977/29565894-cd7c2278-8782-11e7-95f3-25ea50b41371.png)

cluster가 아닌 single node에서 계산하겠다하는 것이다.
gpu 1080 사용
    - 작업 상태를 확인하기(enqueue인거 보니 아직 큐에 들어있는 상태)
![image](https://user-images.githubusercontent.com/14160977/29565902-d2d733ca-8782-11e7-80a5-132487b02546.png)

    - 실행이 되면 -> Enqueued 에서 Running -> Finished으로 바뀐다
![image](https://user-images.githubusercontent.com/14160977/29565906-d70f7d3a-8782-11e7-9ca6-0b7694ccab5c.png)

36번 계산 노드에서 실행을 했다는 걸 알수있다.

    - 내가 돌린 작업 현황 다 보는 방법
![image](https://user-images.githubusercontent.com/14160977/29565910-dc180928-8782-11e7-983d-bc7c29a735f4.png)

    - 실행이 완료되면 stdout과 stderr가 생긴다

![image](https://user-images.githubusercontent.com/14160977/29565921-e506bd40-8782-11e7-9b20-6f61b8fbeb50.png)

a의 결과값인 hi를 볼 수 있다. 

    -thorq --add 할때 여러가지 옵션이 있다.
    - --mode mpi
    - --node [n] n개 노드에서 MPI 프로그램 실행
    - --device gpu/1080 GPU사용
    - --timeout [t] t초 후에 강제 종료
    - --name [name] 작업 이름 지정 

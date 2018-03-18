이 프로젝트는 병렬 프로그래밍 이론 시간에 배운 wait-free snapshot 기법을 C++로 구현해보는 프로젝트입니다.

<br />

# Snapshot

[Snapshot](https://en.wikipedia.org/wiki/Snapshot_(computer_storage))이란 특정 시점에서의 시스템의 상태를 의미합니다. 이 프로젝트에서 snapshot은 update를 진행하기 전의 상태를 의미합니다. 이 snapshot을 받아오는 과정을 collect라고 합니다. Single writer, Multi reader register의 배열로 이루어집니다. 

<br />

# Atomic Snapshot

Atomic Snapshot은 snapshot을 collect하여 받아오고 update를 진행합니다. 그러나 update를 진행하는 스레드가 여러개일 때(concurrently update), update한 결과는 linearizable하지 않을 수 있습니다. 

<br />

# Simple Snapshot

Simple Snapshot은 Atomic Snapshot이 update한 결과, linearizable하지 않은 상황을 막기 위해 label을 이용하여 update가 진행된 history를 같이 저장합니다. collect를 2번 진행하고 그 결과인 snapshot이 서로 같지 않으면, 이 과정을 반복합니다. 성공한다면 clean cut을 가져온 것이므로 update를 진행합니다. 

그러나 성공할 때까지 반복하므로 scan에 bound가 없어 scan은 wait-free가 아니게 됩니다. 

<br />

# Wait-free snapshot

Simple Snapshot에서 scan의  bound가 없어 starvation이 일어나는 것을 막기 위해 bound를 추가해 준 것이 wait-free snapshot입니다.

collect를 2번하여 가져온 snapshot을 비교하여 clean cut일 때는 받아온 snapshot을 반환하고 update를 합니다.

만약 2개의 snapshot이 다른 경우(특정 스레드가 update를 진행한 경우), 다시 collect를 하여 변경된 snapshot을 받아오고, 이전에 update를 했던 스레드가 다시 update를 진행한 경우에는 그 스레드의 snapshot을 반환합니다. 다른 스레드가 처음 변경 했을 때에는 위 과정을 반복합니다. 더 이상 변경되지 않은 경우 받아온 snapshot을 반환합니다.

위와 같이 진행한다면, 다른 스레드에서 update가 계속 진행되더라도, 2번 update가 되었다면 그 스레드가 clean cut을 받았다는 의미이므로 그 스레드의 snapshot을 받아오는 bound가 설정됩니다. 따라서 wait-free가 될 수 있습니다.

<br />

# Implementation

프로젝트의 프로토콜은 `./run N`으로 실행하여 생성할 스레드의 개수(N)를 받아 그 개수만큼 스레드를 생성하고 각 스레드는 임의의 값을 받아 update 하는 작업을 1분 동안 실행하고 종료하는 방식입니다. 출력 결과는 모든 스레드가 실행한 update 개수입니다.

[Threadpool](https://github.com/jkjh0819/ITE4065/blob/master/project3/threadpool.h) 은 N개의 스레드를 생성하고 1분 동안 임의의 값을 진행하는 work를 수행하는 과정을 관리합니다.

[StampedSnap](https://github.com/jkjh0819/ITE4065/blob/master/project3/stampedsnap.h) 은 label과 value, snapshot을 담는 container class입니다. 

[WFSnapshot](https://github.com/jkjh0819/ITE4065/blob/master/project3/wfsnapshot.h) 은 update, scan, collect 명령의 정의를 담는 wait-free snapshot을 구현한 class입니다. 

update의 local variable인 moved vector가 bound의 역할을 수행합니다. 한 번 다른 스레드의 update가 발견(stamp가 다른 경우)되면 그 index에 해당하는 moved value를 true로 변경하고, 한 번 더 그 스레드의 update를 발견하면 그 스레드의 snapshot을 반환하도록 합니다.

<br />

# Result

![Result in Test Server](https://github.com/jkjh0819/ITE4065/blob/master/project3/result-0.png)

![Result in Local MacBook Air](https://github.com/jkjh0819/ITE4065/blob/master/project3/result-local.png)

첫 번째 그래프는 병렬 프로그래밍 수업에서 제공하는 test server에서 나온 결과로, 스레드 갯수가 증가하면서 update 수가 줄어드는 양상을 보입니다. update를 진행하는 스레드의 수가 많아지므로 clean cut을 가져올 수 있는 경우가 줄어들고, 특정 스레드가 2번 update하는 bound도 넓어지게 되어 update 수가 줄어들게 됩니다.

두 번째 그래프는 local machine인 macbook Air에서 진행한 결과로, 스레드 개수가 2개 까지는 증가하는 양상을 보이나, 이후에는 첫 번째 그래프와 같은 양상을 보입니다. 스레드 개수가 2개일 때, bound가 증가하지만 넓게 증가하지는 않으므로 더 많은 update를 수행한 것으로 생각됩니다.
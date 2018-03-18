이 프로젝트는 Concurrency control 기법 중 하나인 Two-phase locking 을 Readers-writer lock과 함께 간단한 형태로 구현해보는 프로젝트입니다.
<br />

# Basic Idea

랜덤한 3개의 레코드를 선택하여 첫 번째 레코드는 reader lock을, 두세번 째 레코드는 writer lock을 잡습니다.

각 lock이 요청될 때 deadlock check를 수행하고 결과에 따라 roll back 하거나 waiting, 혹은 lock을 잡습니다.

deadlock 체크는 dependency를 보고 cycle이 있는지 확인합니다. cycle이 존재하는 경우 deadlock으로 판정합니다.

<br />

### Reader-Writer Lock
[Reader-Writer Lock](https://en.wikipedia.org/wiki/Readers%E2%80%93writer_lock) 에 구현되어 있습니다.

Reader  Lock 은 shared lock으로 다른 Writer Lock이 없을시 여러 Reader Lock이 동시에 잡을 수 있습니다.

Writer Lock은 exclusive lock으로 다른 lock을 배제하고 lock을 잡습니다.

Reader-Writer Lock의 구현은 [RWLock](https://github.com/jkjh0819/ITE4065/tree/master/project2/rwlock.h)에 되어있습니다.

- Reader Lock이 요청되는 경우

큐 제일 앞에 있거나 앞에 Writer Lock이 없다면 잡을 수 있습니다. 잡은 후에는 reader의 수(numReaders) 그 외에는 writer condition variable을 wait합니다.

- Reader Lock이 해제되는 경우

reader의 수(numReader)를 감소시키고 writing flag가 켜져 있고 numReader의 수가 0이 되면 reader condition variable을 notify 하여 대기하는 writer lock을 깨웁니다. writing flag가 꺼져있는 경우 writer condition variable에 notify 하여 대기하고 있는 lock 중에 일어날 수 있는 조건이되는 lock이 잡도록 합니다.

- Writer Lock이 요청되는 경우

큐 제일 앞에 있는 writer lock이고 lock을 잡지못한 reader lock이 없는 경우 writing flag를 true로 합니다. reader가 전부 lock을 놓으면 writer lock을 잡습니다.

- Writer Lock이 해제되는 경우 

writing flag를 false로 바꾸고 writer condition variable을 notify합니다. 

- checkQueue

record lock queue를 보고 일어나도 되는 조건인지 판별하여 반환합니다. 해당 조건은 위에 서술되어 있습니다.

true가 반환되어야 wait에서 일어나게 됩니다.

<br />

### 2 Phase-Locking

[2 Phase-Locking](https://en.wikipedia.org/wiki/Two-phase_locking) 

[Transaction::work](https://github.com/jkjh0819/ITE4065/tree/master/project2/transaction.cpp#L32)에 구현되어 있습니다.

lock을 잡는 페이즈와 lock을 푸는 페이즈가 나뉘어 있어 record의 race condition에 의한 value 오류를 방지합니다.

transaction에서 각 reader writer lock 요청이 해결되어야 다음 스텝으로 진행되므로 2PL을 따르고 있다고 할 수 있습니다.

<br />

### DeadLock Checking

[Monitor](https://github.com/jkjh0819/ITE4065/tree/master/project2/monitor.cpp) 에 구현되어 있습니다.

dependThreads는 해당 스레드가 끝나기 위해 끝나야 하는 다른 스레드 들을 담고 있습니다. 

요청이 들어오면 그 요청을 실행한 스레드가 가지는 depend 스레드들을 큐에 넣고 하나씩 꺼냅니다. 꺼낸 스레드가 lock을 요청한 스레드와 같으면 deadlock으로 판정합니다. 꺼낸 스레드의 depend 스레드을 다시 큐에 넣고 반복합니다.

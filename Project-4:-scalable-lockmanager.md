이 프로젝트는 MariaDB내에 있는 lock_sys->mutex라는 global lock을 모든 lock request에 대해 잡음으로써 발생하는 성능저하를 scalable lock design으로 변경하여 해결하는 프로젝트입니다. Milestone 1은 read-only workload에 대해 성능저하를 해결하고, Milestone2는 read-write workload에 대해 성능저하를 해결하는 목표를 가지고 있습니다.

<br> 

현재 Milestone1까지 진행되었기 때문에, write operation에 대해 correctness가 보장되지 않습니다. 모든 테스트는 global lock을 풀기 전에 설정된 데이터 레코드를 가지고 진행합니다. (commit 7e7e324)

<br>

# 병목 확인 방법

2017 ITE4065 Piazza 게시된 mariaDB Install.pdf를 참고하여 데이터 디렉토리까지 생성합니다.  ` ./mysqld --defaults-file=../my.cnf` 로 DB를 시작하고, 이후 ` ./mysql -u root`로 실행하여 
```
CREATE DATABASE sbtest;
CREATE USER sbtest@localhost;
GRANT ALL PRIVILEGES ON sbtest.* TO sbtest@localhost;
```
명령으로 테스트용 데이터베이스를 생성합니다. 이후 `sysbench --threads=4 --rand-type=uniform --mysql-user=root --mysql-socket=../run/mariadb.sock --db-driver=mysql oltp_read_only.lua prepare` 로 레코드를 생성해줍니다.

만들어진 테스트용 db를 이용하여 mariadb/test폴더에서 sysbench로 성능을 측정합니다. 

1. sudo perf record -g- p \`pidof mysqld\`
2. sudo sysbench --threads=5 --rand-type=uniform --mysql-user=root --mysql-socket=../run/mariadb.sock --db-driver=mysql oltp_read_only.lua run
3. 나온 perf.data 를 sudo perf report -g graph --no-children 으로 실행 후 병목 확인

![benchmark result about read-only workload in global lock](https://github.com/jkjh0819/ITE4065/blob/master/project4/mariadb/result/global_lock_delay.png)

제일 상단에서 global lock에 의한 딜레이가 걸리는 것을 볼 수 있습니다.

# Milestone 1 (Scalable lock about Read-only workload)

global lock을 잡음으로써 발생하는 성능저하를 해결하기 위해, record에 대한 lock을 lock-free list로 관리합니다. lock-free list는 insert, delete, search시에 lock을 잡지 않습니다. lock-free list를 구성하는 핵심 부분들은 아래에서 설명합니다.

## Lock insert

read-only workload에 의해 들어오는 요청들은 lock_clust_rec_read_check_and_lock 함수를 통해 lock_rec_lock을 호출합니다. lock_rec_lock 실행 전후로 lock을 잡고 푸는게 원래 디자인입니다. 그러나 그 lock을 잡지 않기 위해 lock_rec_lock을 lock-free list의 lock insert로 향하도록 루트를 변경합니다. 따라서 read-only workload에 의해 실행되는 함수의 콜스택은 아래와 같습니다.
- lock_clust_rec_read_check_and_lock -> project4_lock_rec_lock -> project4_lock_rec_lock_fast -> project4_create -> project4_lock_alloc and project4_lock_add -> project4_lock_rec_insert_to_tail  

- project4_lock_alloc에서는 ut_malloc_nokey를 이용하여 lock_t에 대해 메모리를 할당하고 초기화합니다. 
- project4_lock_add에서는 project4_lock_rec_insert_to_tail을 이용하여 record lock을 관리하는 lock-free list에 insert를 하고, trx_locks에 해당 lock을 추가합니다.
- project4_lock_rec_insert_to_tail 은 lock을 넣으려고 하는 record lock list의 tail에 해당 lock을 TAS로 insert 하고, 이전 lock의 hash(next pointer의 역할)에 해당 lock을 연결해줍니다. 만약 tail 이 null 이라면 head가 비어있다는 소리이므로 해당 lock을 head에 넣어줍니다.

Atomic operation인 gcc built in TAS(__sync_lock_test_and_set)를 이용하여 lock-free하게 insert를 진행합니다.
tail의 변경을 여러 thread가 요청하더라도 TAS에 의해 contention이 생기므로 이전 tail에 새로운 lock이 연결되는 것이 보장되어 있습니다.

## Lock logical delete

commit 쿼리가 들어오면, 해당 transaction이 잡았던 lock들을 풀게 됩니다. 이 때 바로 free를 하게 되면 그 lock을 탐색하면서 작업하던 transaction들이 garbage로 향하거나, 해제되어 접근할 수 없어 원래 하려던 작업들을 올바르게 할 수 없게 됩니다. 따라서 lock-free list의 delete순서는 다음과 같습니다.

1. logical delete : 해당 lock의 소유주(transaction)가 자신이 지우려는 lock의 state를 false로 변경합니다.

2. detach logical deleted lock and link to garage collect list : 자신이 지우려는 lock을 찾기위해 lock-free list를 탐색하면서 다음으로 탐색해야할 lock(cur_lock->hash, next_lock)가 logical delete된 상태라면, CAS로 cur_lock->hash 를 next_lock->hash로 바꿔줌으로써 이후에 해당 record의 lock-free list를 탐색하는 transaction들이 볼 수 없도록 합니다. CAS가 성공하면, global timestamp(현재 실행되고 있는 transaction들의 timestamp보다 큰 수)를 받아 next_lock에 넣어주고 next_lock을 garage collect list에 연결해 줍니다.

3. physical delete : garage collect list를 탐색하면서 physical delete를 하도록 TAS에 의해 선정된 victim thread는 현재 실행중인 transaction의 timestamp 중 가장 작은 timestamp(min_timestamp)를 찾고, garage collect list에서 min_timestamp보다 작은 timestamp를 가진 lock들을 ut_free로 해제시켜줍니다.

<br>

2번의 garage collect list에 연결하는 과정에서 old_gclist_tail에 hash에 next_lock을 달아주게 되면 해당 next_lock을 들고 연산 전까지 영겁의 시간을 보내고 있는 transaction이 다음 연산을 진행하려고 할 때 record lock list가 아닌, garage collect list를 탐색할 수 있습니다. 따라서 garage collect list가 연결되는 next pointer는 gc_hash라는 이름으로 별도로 존재하도록 디자인하였습니다.

연결을 끊어내고 next_lock->hash를 연결 해야하는데, 그 상황에서 tail이 바뀌었으나 아직 이전 tail에 연결이 되지 않은 경우에 연산을 진행하면 새로 tail에 연결된 lock은 list head에서 탐색을 할 수 없습니다. 따라서 tail이 자기자신을 가리키지 않는데 next_lock->hash가 NULL인 경우에는 next_lock->hash가 NULL이 아닐 때까지 spin하면서 대기합니다.

timestamp는 trx_sys에서 관리하며, trx_commit이 실행될 때마다 atomic operation인 __sync_fetch_and_add로 timestamp를 transaction에게 부여함과 동시에 1 증가시킵니다.

### Garage Collect

lock을 logically delete한다 해도, list에서 접근할 수 없도록 끊어내는 시점과 차이가 있기 때문에 바로 해제를 하면 list에서 해당 lock을 접근하던 transaction이 bad pointer로 접근하게 됩니다. 따라서 lock을 처음 지울 때는 mark만 해두고 다른 transaction에게 list 연결을 끊는 것과 garage collect list link를 위임합니다. list 연결을 끊고 garage collect list에 link하는 작업은 atomic operation인 CAS로 여러 thread간의 contention을 둡니다. 

garage collect list에서 physical delete하는 victim thread는 실행되고 있는 transaction의 timestamp중 가장 작은 timestamp를 기준으로, 그것보다 작은 timestamp를 가진 lock들을 해제합니다. transaction timestamp 중 가장 작은 timestamp 보다 현재 lock의 timestamp가 작다는 의미는 현재 transaction들이 그 lock을 record lock list에서 볼 수 없다는 것을 의미합니다. 따라서 그 lock을 잡고있거나, 연산하려는 thread가 없기 때문에 안전하게 해제가 가능합니다. 

garage collect list는 victim thread가 physical delete를 진행하고 있는 상황에서도 새로운 tail이 달리기 때문에 garage collect list를 돌기 전에 bound를 설정합니다. 그 bound는 garage collect list를 돌기 직전의 tail을 받아 그 tail까지만 돌도록 하는 것으로 합니다.

garage collect list를 순회하면서 physical delete를 진행하는 thread를 하나만 두는 것이, 여러 thread가 동시에 garage collect list를 정리하려고 하는 것보다 효율적입니다. 여러 thread가 garage collect list에서 free하고 다음 lock으로 넘어가는 것을 안전하게 하기 위해서는 별도의 contention을 두어야 하는데, 모든 thread가 contention이 만족될 때까지 계속 도는 것보다는 victim thread가 맡아서하는 것이 다른 쿼리를 처리하는데 있어서 더 좋습니다.


## 성능 확인
![benchmark result about read-only workload in lock free list](https://github.com/jkjh0819/ITE4065/blob/master/project4/mariadb/result/remove%20bottleneck.png)

위에서 확인했던 delay에 걸리는 bottleneck이 사라졌음을 확인할 수 있습니다.

## Issue

현재 Garage Collect list를 탐색하면서 physical delete를 하는 transaction은 lock을 해제한 transaction 중에서 garage collect list lock을 잡은 victim transaction이 진행하도록 디자인되어 있습니다. 해당 garage collect list lock을 잡은 시점의 old tail까지만 탐색을 진행하므로, garage collect list는 점점 길어지게 되고, commit의 수가 증가할 수록, thread 수가 증가할 수록 physical delete가 느려지게 됩니다. 이 문제는 garage collect를 전담 thread를 생성하여 진행하도록 하고, record 별로 garage collect list를 생성하여 record 를 순회하면서 physical delete를 진행하여 해결할 수 있을 것으로 생각됩니다.

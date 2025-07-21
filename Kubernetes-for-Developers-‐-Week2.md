### Chapter 4. Automated Operations
* liveness probe: 컨테이너가 실행 중인지 여부를 결정
  * 컨테이너 부팅시 live(통과) 상태로 시작 (컨테이너는 Pod가 그렇지 않다는 것을 증명할때까지 live 상태인 것으로 간주)
* readiness probe: 컨테이너가 트래픽을 수신할 수 있는지 여부를 결정
  * 컨테이너 부팅시 unready(실패) 상태로 시작 (컨테이너는 트래픽을 처리할 수 있다는 것이 입증될 때까지 트래픽을 처리할 수 없는 것으로 간주)
* 두 개의 Probe 유형을 사용하는 이유
  * 부팅시 상태를 확인
  * sensitivity(감도)와 recovery time(복구 시간) 때문
* Probe types: HTTP / TCP / BASH SCRIPT
* Updating live applications
  * Rolling update strategy
    * kubernetes가 제공하는 기본적인 zero-downtime 업데이트 전략은 rolling update
    * 새로운 버전으로 구성된 파드가 그룹으로 생성 -> 새로운 파드 그룹이 사용 가능할때까지 기다린 다음 이전 버전을 실행하고 있는 동일한 개수의 파드를 종료 -> 모든 파드가 새 버전을 실행할때까지 이 과정을 반복
    * 이 전략 사용시 애플리케이션의 두 버전이 한동안 동시에 실행될 수 있어야 함
  * Re-create strategy
    * 이전 버전의 모든 파드를 삭제하고 새로운 버전의 대체 파드를 스케줄링
    * zero-downtime 방식이 아님
  * Blue/green strategy
    * 새로운 애플리케이션 버전이 기존 버전과 함께 배포되는 롤아웃 전략
    * 새로운 버전이 완전히 배포 및 테스트되고, 서비스할 준비가 되고 나면 구 버전의 애플리케이션은 사용이 중단되고 새로운 버전을 통해 서비스됨
    * 장점: 롤아웃/롤백 속도가 빠름
    * 단점: 컴퓨팅 리소스 두배 소모, kubernetes deployment에서는 직접 지원이 안됨

### Chapter 5. Resource Management
* Pod scheduling
  * Quality of service: 노드의 리소스가 부족해지고 리소스를 회수하기 위해 Pod를 강제로 제거해야하는 경우, Pod에 순위를 지정하여 먼저 제거할 Pod를 선택
    * GUARANTEED CLASS
      * Pod가 요청한 리소스만큼 각 Pod가 사용하도록 보장하기 때문에 가장 안정적
      * 다양한 조건에서 항상 동일한 리소스를 사용할 수 있으며, 스케줄링된 것보다 많은 리소스는 사용할 수 없기 때문에 노드에서 제거되지 않음
    * BURSTABLE CLASS
      * requests보다 limits를 높게 설정
      * 리소스에 여유가 있는 경우 일시적으로 burst해서 사용가능
      * 메모리와 같은 리소스 요청을 초과하지 않는 한 Pod eviction으로 부터 안전
    * BEST EFFORT
      * requests나 limits 값이 설정되지 않은 Pod는 Best Effort로 간주
      * 리소스 경합이 발생하면 노드에서 가장 먼제 eviction됨
  * Evictions
    * 메모리와 같은 유한한 리소스에 대해 경합이 발생하는 경우, 요청된 값 이상으로 리소스를 사용하는 Pod를 제거하여 리소스를 회수
  * Priority
    * 순위를 조정하기 위해 priority class를 통해 Pod에 할당할 수 있는 정수
    * 우선순위에 따라 정렬된 다음 사용량이 요청값보다 많은지를 고려해 정렬
    * 요청값보다 덜 사용하는 Pod는 우선순위에 관계없이 eviction 대상에 미포함
  * Preemption
    * 용량이 확보될때까지 기다리지 않고 우선순위가 높은 워크로드가 낮은 워크로드를 밀어내고 실행되게 할 경우 사용
    * deployment나 다른 관리형 워크로드 유형에 속하는 pod가 자원부족으로 eviction되면 kubernetes는 해당 pod를 잊지 않고 다시 스케줄링함
* Calculating Pod resources
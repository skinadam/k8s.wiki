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
  * Quality of service
    * GUARANTEED CLASS
    * BURSTABLE CLASS
    * BEST EFFORT
  * Evictions, priority, and preemption
* Calculating Pod resources
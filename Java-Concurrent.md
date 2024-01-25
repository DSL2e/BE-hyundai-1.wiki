>  스프링 부트에서 사용되는 내장 톰캣은 Java의 java.util.concurrent 패키지에서 제공하는 ThreadPoolExecutor를 기반으로 하는 스레드 풀을 사용하여 쓰레드를 생성

>  내장 톰캣의 스레드 풀 설정은 application.properties 또는 application.yml 파일을 통해 조절할 수 있음

## Concurrent 패키지 정리
 > 병행 프로그래밍에서 유용하게 사용하는 패키지
 - Locks : 상호 배제를 사용할 수 있는 클래스 제공
 - Atomic : 동기화가 되어 있는 변수 제공
 - Executors : 쓰레드 풀 생성, 쓰레드 생명 주기 관리, Task 등록과 실행 등을 간편하게 처리
 - Queue : thread-safe한 FIFO queue 제공
 - Synchronizers : 특수한 목적의 동기화를 처리하는 5개의 클래스(Semaphore, CountDownLatch, CyclicBarrier, Phaser, Exchanger)

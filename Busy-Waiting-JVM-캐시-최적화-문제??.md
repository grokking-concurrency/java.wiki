
<img width="617" alt="image" src="https://github.com/user-attachments/assets/c4cb0919-70d3-4862-a24d-d994ef7c28b5" />


```java
package chapter07;

import java.util.LinkedList;
import java.util.Queue;

public class MissionA2 {

    private record Washload(int number) {
    }

    private static class Washer extends Thread {

        private static final long WASHING_TIME = 4000L;

        private static final String THREAD_NAME = "Washer";

        private final Queue<Washload> inQueue;
        private final Queue<Washload> outQueue;

        public Washer(Queue<Washload> inQueue, Queue<Washload> outQueue) {
            super(THREAD_NAME);
            this.inQueue = inQueue;
            this.outQueue = outQueue;
        }

        @Override
        public void run() {
            while (!inQueue.isEmpty()) {
                Washload washload = inQueue.poll();
                System.out.printf("%s: washing Washload #%d...%n", THREAD_NAME, washload.number());
                try {
                    Thread.sleep(WASHING_TIME);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                outQueue.add(washload);
            }
        }
    }

    private static class Dryer extends Thread {

        private static final long DRYING_TIME = 2000L;

        private static final String THREAD_NAME = "Dryer";

        private final Queue<Washload> inQueue;
        private final Queue<Washload> outQueue;

        public Dryer(Queue<Washload> inQueue, Queue<Washload> outQueue) {
            super(THREAD_NAME);
            this.inQueue = inQueue;
            this.outQueue = outQueue;
        }

        @Override
        public void run() {
            try {
                while (true) {
                    if (inQueue.isEmpty()) {
//                        Thread.sleep(10);
                        continue;
                    }

                    System.out.println("PASSED");

                    Washload washload = inQueue.poll();

                    System.out.printf("%s: drying Washload #%d...%n", THREAD_NAME, washload.number());
                    Thread.sleep(DRYING_TIME);

                    outQueue.add(washload);
                }
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

    private static class Folder extends Thread {

        private static final String THREAD_NAME = "Folder";

        private static final long FOLDING_TIME = 2000L;

        private final Queue<Washload> inQueue;

        public Folder(Queue<Washload> inQueue) {
            super(THREAD_NAME);
            this.inQueue = inQueue;
        }

        @Override
        public void run() {
            try {
                while (true) {
                    if (inQueue.isEmpty()) {
//                        Thread.sleep(10);
                        continue;
                    }

                    Washload washload = inQueue.poll();

                    Thread.sleep(FOLDING_TIME);
                    System.out.printf("%s: folding Washload #%d done!%n", THREAD_NAME, washload.number());
                }
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
    }

    private static class Pipeline {

        private static final int WASH_LOAD_COUNT = 4;

        private void runConcurrently() {
            Queue<Washload> toBeWashed = assembleLaundryForWashing();
            Queue<Washload> toBeDried = new LinkedList<>();
            Queue<Washload> toBeFolded = new LinkedList<>();

            Washer washer = new Washer(toBeWashed, toBeDried);
            Dryer dryer = new Dryer(toBeDried, toBeFolded);
            Folder folder = new Folder(toBeFolded);

            try {
                washer.start();
                dryer.start();
                folder.start();

                washer.join();
                dryer.join();
                folder.join();

                System.out.println("All done!");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        private Queue<Washload> assembleLaundryForWashing() {
            Queue<Washload> washloads = new LinkedList<>();

            for (int i = 0; i < WASH_LOAD_COUNT; i++) {
                washloads.add(new Washload(i + 1));
            }

            return washloads;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Pipeline pipeline = new Pipeline();
        pipeline.runConcurrently();
    }
}
```

<img width="733" alt="image" src="https://github.com/user-attachments/assets/6388df37-6901-4c91-ad11-f25fe4975bd2" />

<img width="733" alt="image" src="https://github.com/user-attachments/assets/b7223c2b-55c2-456d-bc8f-0ef56a1fb452" />

<img width="617" alt="image" src="https://github.com/user-attachments/assets/59b196a6-9afb-4c7c-9e42-e296815049fc" />

<img width="734" alt="image" src="https://github.com/user-attachments/assets/1aa63237-ca14-4711-9eec-7b638337d35c" />

이러니 잘 동작되었다...

---

<img width="617" alt="image" src="https://github.com/user-attachments/assets/626485a0-81f6-404b-b2cf-091fa49b35c1" />

sleep의 유무에 따라 결과가 달라지기 때문에 위와 같이 질문함

<img width="734" alt="image" src="https://github.com/user-attachments/assets/4310f63d-7237-4085-b47c-1da896ffbcc3" />
<img width="734" alt="image" src="https://github.com/user-attachments/assets/8e046fc4-50a7-4e4b-b306-9fe66be09a3d" />

<img width="617" alt="image" src="https://github.com/user-attachments/assets/39942673-eea3-469d-874a-fe642f380b9f" />

<img width="734" alt="image" src="https://github.com/user-attachments/assets/b2698fd7-8327-4004-a42b-f44a5dd75724" />

---
### [참고한 글 : 자바의 동시성 이슈](https://highright96.tistory.com/104)


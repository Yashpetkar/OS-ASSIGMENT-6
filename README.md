

---

# 🧠 1. What is IPC (Inter-Process Communication)?

👉 In an operating system, each program runs as a **process**.
👉 Normally, processes **do NOT share data directly**.

So, if two programs need to exchange information → we use **IPC**.

---

## 🏏 In Your Problem

You have **two separate processes**:

### 🔵 Score Updater Process

* Generates cricket score
* Example:

  * Runs = 50 → 60 → 70
  * Wickets = 1 → 2 → 3

---

### 🟢 Score Reader Process

* Reads updated score
* Displays on screen

---

👉 Problem:
They are separate → so they need IPC to communicate.

---

# 🔁 Overall Working Flow

```
Updater Process  ───►  IPC Mechanism  ───►  Reader Process
      (writes)                            (reads & displays)
```

---

# 🥇 2. POSIX Shared Memory (Detailed Concept)

## 💡 Core Idea:

👉 Both processes share a **common memory block**

Think:

> Like a **shared notebook** where
> one writes → other reads

---

## 📌 Step-by-Step Working:

### Step 1: Create Shared Memory

* Updater uses `shm_open()`
* This creates a memory object in OS

---

### Step 2: Set Size

* `ftruncate()` defines size of memory

---

### Step 3: Map Memory

* `mmap()` connects memory to process

👉 Now process can use it like a variable

---

### Step 4: Write Data

Updater writes:

```c
runs = 100;
wickets = 2;
```

---

### Step 5: Reader Access

* Reader opens same memory
* Reads values

---

### Step 6: Cleanup

* `shm_unlink()` removes memory

---

## 📦 Data Structure

```c
struct score {
    int runs;
    int wickets;
};
```

---

## ⚙️ Real Flow

```
[Shared Memory]
   runs = 120
   wickets = 3

Updater → writes
Reader → reads
```

---

## 👍 Advantages

* Very fast (no copying)
* Real-time updates

## 👎 Disadvantages

* No protection (can overwrite)
* Needs synchronization (not required here for simple case)

---

# 🥈 3. Message Queue (Detailed Concept)

## 💡 Core Idea:

👉 Processes communicate by sending **messages**

Think:

> Like sending messages in WhatsApp 📱

---

## 📌 Structure of Message

```c
struct msg {
    long type;
    int runs;
    int wickets;
};
```

---

## 📌 Step-by-Step Working

### Step 1: Create Queue

* `msgget()` creates message queue

---

### Step 2: Send Message

Updater uses:

```c
msgsnd()
```

👉 Message goes into queue

---

### Step 3: Store in Queue

```
Queue:
[100/2]
[110/3]
[120/3]
```

---

### Step 4: Receive Message

Reader uses:

```c
msgrcv()
```

👉 Gets message one by one

---

### Step 5: Delete Queue

* `msgctl()`

---

## ⚙️ Real Flow

```
Updater → sends → [QUEUE] → Reader receives
```

---

## 👍 Advantages

* Safe communication
* No overwriting
* Works like buffering

## 👎 Disadvantages

* Slight delay
* More system calls

---

# 🥉 4. Named Pipe (FIFO) (Detailed Concept)

## 💡 Core Idea:

👉 Data flows in **one direction only**

Think:

> Like water in a pipe 🚰

---

## 📌 FIFO = First In First Out

👉 First data written → first data read

---

## 📌 Step-by-Step Working

### Step 1: Create Pipe

```c
mkfifo("fifo", 0666);
```

---

### Step 2: Updater Writes

```c
write(fd, &score, sizeof(score));
```

---

### Step 3: Reader Reads

```c
read(fd, &score, sizeof(score));
```

---

### Step 4: Delete Pipe

```c
unlink("fifo");
```

---

## ⚙️ Real Flow

```
Updater → [FIFO PIPE] → Reader
```

---

## 👍 Advantages

* Very simple
* Easy to implement

## 👎 Disadvantages

* Only one-way
* Slower than shared memory

---

# 🔍 Important Difference (Very Important for Viva)

| Feature       | Shared Memory | Message Queue | FIFO    |
| ------------- | ------------- | ------------- | ------- |
| Data Handling | Direct memory | Messages      | Stream  |
| Speed         | Fastest ⚡     | Medium        | Slow    |
| Direction     | Both          | Both          | One-way |
| Complexity    | Medium        | Medium        | Easy    |

---

# 🎯 When to Use What?

| Situation          | Best Choice   |
| ------------------ | ------------- |
| High speed needed  | Shared Memory |
| Safe communication | Message Queue |
| Simple program     | FIFO          |

---



# 🎯 Step 1: Choose your method

Use this formula:

👉 `(RollNo % 3) + 1`

| Result | Use this            |
| ------ | ------------------- |
| 1      | POSIX Shared Memory |
| 2      | Message Queue       |
| 3      | Named Pipe (FIFO)   |

---

# 🥇 OPTION 1: POSIX Shared Memory (Easiest to understand)

## 📌 Idea:

* One program **writes score**
* Another program **reads score**
* Both share same memory

---

## 🧠 Structure

```c
struct score {
    int runs;
    int wickets;
};
```

---

## 🔵 Updater Program (writer.c)

```c
#include <stdio.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>

struct score {
    int runs;
    int wickets;
};

int main() {
    int fd = shm_open("/cricket", O_CREAT | O_RDWR, 0666);
    ftruncate(fd, sizeof(struct score));

    struct score *s = mmap(0, sizeof(struct score),
                           PROT_WRITE, MAP_SHARED, fd, 0);

    for (int i = 0; i < 5; i++) {
        s->runs += 10;
        s->wickets += 1;

        printf("Updated Score: %d/%d\n", s->runs, s->wickets);
        sleep(2);
    }

    return 0;
}
```

---

## 🟢 Reader Program (reader.c)

```c
#include <stdio.h>
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>

struct score {
    int runs;
    int wickets;
};

int main() {
    int fd = shm_open("/cricket", O_RDONLY, 0666);

    struct score *s = mmap(0, sizeof(struct score),
                           PROT_READ, MAP_SHARED, fd, 0);

    for (int i = 0; i < 5; i++) {
        printf("Current Score: %d/%d\n", s->runs, s->wickets);
        sleep(2);
    }

    shm_unlink("/cricket");
    return 0;
}
```

---

## ▶️ Run

```bash
gcc writer.c -o writer -lrt
gcc reader.c -o reader -lrt

./writer &
./reader
```

---

# 🥈 OPTION 2: Message Queue (Medium difficulty)

## 📌 Idea:

* Updater **sends score**
* Reader **receives score**

---

## 🔵 Updater (sender.c)

```c
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct msg {
    long type;
    int runs;
    int wickets;
};

int main() {
    int msgid = msgget(1234, 0666 | IPC_CREAT);

    struct msg m;
    m.type = 1;

    for (int i = 0; i < 5; i++) {
        m.runs += 10;
        m.wickets += 1;

        msgsnd(msgid, &m, sizeof(m) - sizeof(long), 0);
        printf("Sent: %d/%d\n", m.runs, m.wickets);
        sleep(2);
    }

    return 0;
}
```

---

## 🟢 Reader (receiver.c)

```c
#include <stdio.h>
#include <sys/ipc.h>
#include <sys/msg.h>

struct msg {
    long type;
    int runs;
    int wickets;
};

int main() {
    int msgid = msgget(1234, 0666 | IPC_CREAT);

    struct msg m;

    for (int i = 0; i < 5; i++) {
        msgrcv(msgid, &m, sizeof(m) - sizeof(long), 1, 0);
        printf("Received: %d/%d\n", m.runs, m.wickets);
    }

    msgctl(msgid, IPC_RMID, NULL);
    return 0;
}
```

---

# 🥉 OPTION 3: Named Pipe (FIFO) (Very easy)

## 📌 Idea:

* One process writes → pipe
* Other reads ← pipe

---

## 🔵 Updater (writer.c)

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/stat.h>

struct score {
    int runs;
    int wickets;
};

int main() {
    mkfifo("fifo", 0666);

    int fd = open("fifo", O_WRONLY);

    struct score s = {0, 0};

    for (int i = 0; i < 5; i++) {
        s.runs += 10;
        s.wickets += 1;

        write(fd, &s, sizeof(s));
        printf("Written: %d/%d\n", s.runs, s.wickets);
        sleep(2);
    }

    close(fd);
    return 0;
}
```

---

## 🟢 Reader (reader.c)

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

struct score {
    int runs;
    int wickets;
};

int main() {
    int fd = open("fifo", O_RDONLY);

    struct score s;

    for (int i = 0; i < 5; i++) {
        read(fd, &s, sizeof(s));
        printf("Read: %d/%d\n", s.runs, s.wickets);
    }

    close(fd);
    unlink("fifo");
    return 0;
}
```

---


---


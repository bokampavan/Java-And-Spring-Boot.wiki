### Redis Pipeline + Transaction (Jedis Example)

    Pipeline pipeline = conn.pipelined(); // start pipeline
    pipeline.multi();                     // start transaction
    pipeline.discard();                   // discard the queued operations for transaction
    pipeline.sync();                      // send all commands

---

#### Step-by-step Explanation

1. **`Pipeline pipeline = conn.pipelined();`**  
   - Starts a **pipeline**.  
   - Instead of sending commands one by one, Jedis batches them up and sends them in one go.  
   - Improves performance by reducing round-trips to Redis.  
   - Results are available only after calling `pipeline.sync()`.

2. **`pipeline.multi();`**  
   - Tells Redis to start a **transaction** (`MULTI`).  
   - Commands after this point are queued and won’t run until `EXEC` is called.  
   - Guarantees **atomic execution** if committed.

3. **`pipeline.discard();`**  
   - Cancels the transaction (`DISCARD`).  
   - Clears all queued commands inside the transaction block.  
   - Nothing will be executed from the transaction.

4. **`pipeline.sync();`**  
   - Sends all buffered commands (`MULTI` + `DISCARD`) to Redis.  
   - Since the transaction was discarded, **no changes happen** in Redis.

---

#### ✅ Summary
This sequence opens a pipeline, starts a transaction, discards it, and then flushes everything to Redis.  
The final effect is **no operations executed** on Redis.

---

> ⚡ Tip:  
> - Use **pipelining** to batch commands for performance.  
> - Use **transactions (`MULTI`/`EXEC`)** to ensure atomicity.  
> - You can use them together, but in this example the transaction is discarded, so nothing is applied.




# Redis Pipeline + Transaction (Jedis)

This section explains how to use **Redis Pipeline** and **Transactions** together in Jedis, including how they interact, the flow of commands, and best practices.

---

## Overview

- **Pipeline**: Client-side buffering mechanism that batches multiple commands to reduce network round trips.
- **Transaction (MULTI/EXEC)**: Server-side mechanism that ensures multiple commands are executed atomically.
- Using **pipeline + transaction** allows you to queue commands for atomic execution **and** minimize network latency by sending all commands in one trip.

---

## Step-by-Step Explanation

```java
Jedis conn = new Jedis("localhost");
Pipeline pipeline = conn.pipelined(); // 1. Start pipeline (client-side buffer)

pipeline.multi();                     // 2. Start transaction (server queues commands after MULTI)
Response<String> r1 = pipeline.set("foo", "bar"); 
Response<Long> r2 = pipeline.incr("counter");     // 3. Queue commands in transaction

pipeline.exec();                      // 4. Execute transaction atomically
pipeline.sync();                      // 5. Flush all pipelined commands to Redis
```

**Flow Breakdown**

1. **pipelined()**: Creates a client-side buffer; nothing is sent yet.  
2. **multi()**: Added to buffer; marks start of a transaction in Redis.  
3. **Queue commands**: Commands like `SET` or `INCR` are added to buffer but not executed yet.  
4. **exec()**: Added to buffer; when received by Redis, executes all queued commands atomically.  
5. **sync()**: Sends all buffered commands (MULTI, queued commands, EXEC) to Redis in **one network round trip**, returning results via `Response<T>` objects.

## Step by Step Flow
<img width="716" height="456" alt="image" src="https://github.com/user-attachments/assets/8b5047f5-c352-455d-a7ab-253148478b8c" />

---

## Summary

- Pipeline reduces network round trips by batching commands.  
- Transactions ensure atomic execution of multiple commands.  
- Together: you get **atomic operations + improved performance**.  
- Commands are executed on the server **only when `sync()` is called**, regardless of the order they are added in code.  

---

## Tip

- Always use `Response<T>` objects to capture command results in a pipelined transaction.  
- Avoid mixing commands outside the transaction if you need strict atomicity.  
- If a transaction needs to be aborted, use `pipeline.discard()` before `sync()`.





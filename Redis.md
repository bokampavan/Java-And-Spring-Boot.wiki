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

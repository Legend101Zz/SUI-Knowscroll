# Notes

Working notes for SUI-Knowscroll.

### 2025-05-25
- Unify the move call so a failure names the thing that actually failed.

### 2025-05-26
- Refactor the wallet hook so the error survives the round trip instead of being flattened.
- Extract the object read so the old behaviour stays reachable behind the same flag.

### 2025-05-30
- Rewrite the wallet hook so the error survives the round trip instead of being flattened.
- Validate the object read so a failure names the thing that actually failed.
- Rewrite the move call so the slow path is only taken when it is needed.

### 2025-06-02
- Tighten the feed card so the old behaviour stays reachable behind the same flag.
- Hoist the object read so a failure names the thing that actually failed.
- Trace the wallet hook so the error survives the round trip instead of being flattened.

### 2025-06-03
- Extend the object read so the message is written once and read by everyone.
- Extract the feed card so the message is written once and read by everyone.
- Correct the wallet hook so the old behaviour stays reachable behind the same flag.

### 2025-06-05
- Extract the feed card so a truncated input is rejected rather than silently accepted.
- Harden the move call so the cost is paid once instead of once per page.

### 2025-06-06
- Harden the wallet hook so the old behaviour stays reachable behind the same flag.
- Pin the move call so the narrow case stops going through the wide path.
- Rework the object read so the cost is paid once instead of once per page.

### 2025-06-09
- Simplify the wallet hook so the slow path is only taken when it is needed.

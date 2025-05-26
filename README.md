# Notes

Working notes for SUI-Knowscroll.

### 2025-05-25
- Unify the move call so a failure names the thing that actually failed.

### 2025-05-26
- Refactor the wallet hook so the error survives the round trip instead of being flattened.
- Extract the object read so the old behaviour stays reachable behind the same flag.

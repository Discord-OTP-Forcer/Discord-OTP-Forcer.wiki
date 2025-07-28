# Change the ratelimit/delay duration
Modify `src/backend.py` at the following lines:
[L225](https://github.com/Derpitron/Discord-OTP-Forcer/blob/1885d829b739e2c9a0b2a3a7debb4483059deef6/src/backend.py#L225)

[L252](https://github.com/Derpitron/Discord-OTP-Forcer/blob/1885d829b739e2c9a0b2a3a7debb4483059deef6/src/backend.py#L252)

Change the values in the `secrets.choice(range(x, y))` calls to modify the range. E.g if it says `secrets.choice(range(2, 6))`, then the program will sleep for anywhere from 2 to 5 seconds (doesn't include the last value in the range). Read the `range()` docs here https://docs.python.org/3/library/stdtypes.html#range if you want to make custom ranges with weird timings
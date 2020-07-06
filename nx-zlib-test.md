# nx-zlib test
## Unit test

The [test/ directory](https://github.com/libnxz/power-gzip/tree/develop/test)
contains unit test cases. When a new feature or a bug fix is committed, the
developer is expected to write new unit tests.

Just run `make check` and you will find test/run_test_report_*.txt.

## Performance and stress test

* Multithread compress and decompress throughput test:
[run-serials.sh](https://github.com/libnxz/power-gzip/blob/develop/samples/run-series.sh)

## System tests

There is a set of unsafe tests that could crash the kernel, they check if your
system can run libnxz without kernel issues.

Use `make unsafe-check` to run the unity tests or `samples/run_series.sh
<input file> unsafe` for the stress tests.
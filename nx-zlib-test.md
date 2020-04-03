# nx-zlib test
## Unit test

The [test/ directory](https://github.com/libnxz/power-gzip/tree/develop/test)
contains unit test cases. When a new feature or a bug fix is committed, the
developer is expected to write new unit tests.

Just run `run_test.sh` and you will find run_test_report_*.txt.

## Performance and stress test

* Multithread compress and decompress throughput test:
[run-serials.sh](https://github.com/libnxz/power-gzip/blob/develop/samples/run-series.sh)

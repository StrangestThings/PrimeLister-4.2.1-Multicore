# PrimeLister v4.2.1

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C) ![OpenMP](https://img.shields.io/badge/OpenMP-parallel-444444) ![AVX-512](https://img.shields.io/badge/AVX--512-optimized-444444) ![Version](https://img.shields.io/badge/version-4.2.1-blue)

**High-performance parallel prime number generation and counting on modern multicore CPUs.**

PrimeLister is a C++17 implementation of segmented Eratosthenes sieving that combines adaptive modulo-30 wheel factorization, hierarchical cache tiling, persistent thread-local workspaces, SIMD acceleration, and high-throughput 64-bit output materialization.

On an AMD Ryzen 9 9955HX, PrimeLister v4.2.1 achieves **45.3% higher median throughput than OpenMP-parallelized [primesieve 12.18](https://github.com/kimwalisch/primesieve)** when generating all primes up to 15 billion. Its native parallel count-only path achieves a 7.1% higher median throughput than the native primesieve counting API at the same limit, although this smaller advantage requires further confirmation.

## Performance at a glance

**670,180,516 primes · 5.361 GB of logical 64-bit output · 169.52 ms median generation time**

| Workload at N = 15 billion | PrimeLister v4.2.1 | primesieve 12.18 | Relative throughput |
|---|---:|---:|---:|
| Parallel RAM materialization, median | **3.953 B/s** | 2.721 B/s | **1.453×** |
| Parallel RAM materialization, mean | **3.755 B/s** | 2.677 B/s | **1.403×** |
| Parallel RAM materialization, median time | **169.52 ms** | 246.29 ms | 31.2% less time |
| Parallel count-only, median | **7.380 B/s** | 6.893 B/s | **1.071×** |
| Parallel count-only, mean | **7.116 B/s** | 6.983 B/s | 1.019× |
| Single-thread RAM materialization, median | 397.2 M/s | **444.6 M/s** | 0.893× |

B/s = billion primes per second; M/s = million primes per second. The parallel tests request 32 threads; seven measured repetitions per configuration at this limit. Full materialization returns the prime sequence in ordered chunks in RAM, not necessarily in a single contiguous allocation. Disk output and result destruction are excluded from timing. The 31.63 GB/s effective output rate is logical payload throughput, not a physical DRAM bandwidth measurement.

## Features

- Inclusive prime enumeration from 0 to a user-defined upper limit.
- Full 64-bit prime materialization, count-only operation, and optional text export.
- Compact modulo-30 wheel with one byte per 30 consecutive integers.
- 32 KiB inner sieve tiles and adaptive 32–256 KiB outer segments.
- Persistent aligned thread-local workspaces and compact wheel states.
- Fused presieving, specialized marking kernels, and bucket scheduling for large primes.
- AVX-512 vectorized extraction (`VPCOMPRESSQ`), population counting where supported, and non-temporal streaming stores.
- AVX2 and scalar implementation paths, subject to build configuration and processor support.
- OpenMP parallelization and optional command-line thread calibration.
- Benchmark harness, raw measurements, source fingerprints, and statistical audit scripts supplied in the companion research package.

## Architecture

The v3.x series uses the modulo-6 candidate lattice and two composite-marking progressions per base prime. The v4.x series transitions to a modulo-30 wheel, representing only the residues `1, 7, 11, 13, 17, 19, 23, 29`. The primes 2, 3 and 5 are handled explicitly; 1 is excluded.

```text
Base primes up to floor(sqrt(N))
             |
             v
      Adaptive outer segment
             |
             +-- 32 KiB inner tiles: presieve and small-prime lanes
             +-- Compact wheel-state marking for medium primes
             +-- Bucket scheduling for large primes (when required)
             |
             v
      Count survivors OR extract 64-bit prime values
             |
             v
      Ordered RAM chunks / optional text export
```

| Release | Principal architectural change |
|---|---|
| v3.1.1 | Segmented modulo-6 baseline |
| v3.2 | L1-oriented segments, fused presieving, amortized offsets, hardware POPCNT |
| v3.3 | Extended presieving, switch-free marking, AVX2 non-temporal stores |
| v3.4 | 24 KiB segments and AVX-512 presieving/extraction |
| v3.4.1 | Power-of-two 32 KiB geometry combined with AVX-512 pipeline |
| v4.0 | Modulo-30 wheel representation |
| v4.1 | Compact hybrid wheel state and revised bucket scheduling |
| v4.2 | Adaptive two-level cache tiling |
| **v4.2.1** | Persistent worker-local storage, revised thread-team policy, base-prime-scale-driven outer tiling |

In v4.2.1, the parallel generator selects 128 KiB outer segments when the integer square root of the limit exceeds 55,000 and at least 64 inner tiles per requested thread are available; otherwise it uses 32 KiB. Single-threaded execution can use outer segments up to 256 KiB. High-frequency marking remains on 32 KiB inner tiles. Persistent workspaces reduce repeated allocation; they do not imply that every allocation or lock has been eliminated.

## Build and run

### Windows (reference benchmark platform)

Requirements: a 64-bit C++17 compiler, an appropriate OpenMP runtime, and a CPU supporting the selected instruction set. The published benchmarks used MSVC Release x64 and an AVX-512-enabled build on Windows 11.

From an x64 Visual Studio Developer Command Prompt, with the supplied `PrimeLister_4.2.1.cpp` in the working directory:

```bat
cl /nologo /EHsc /O2 /Oi /Ot /GL /std:c++17 /arch:AVX512 /openmp:llvm PrimeLister_4.2.1.cpp /Fe:PrimeLister.exe
```

For a CPU without AVX-512, select an appropriate lower ISA build (e.g. `/arch:AVX2` for an AVX2-capable processor). Do not run a binary compiled for an unsupported instruction set. Runtime feature checks inside the code do not guarantee portability of an entire binary compiled with aggressive ISA flags.

### Linux (example GCC build)

```bash
g++ -O3 -std=c++17 -march=native -fopenmp PrimeLister_4.2.1.cpp -o primelister
```

These are source-derived build examples; they have not been independently validated on a fresh Windows or Linux installation for this README. The published performance figures refer to the Windows reference environment only.

### Usage

```bat
:: Count all primes up to 1 billion
PrimeLister.exe 1000000000 --count --threads 32

:: Generate and retain primes in RAM without writing a file
PrimeLister.exe 1000000000 --no-output --threads 32

:: Generate all primes up to 15 billion (requires substantial free RAM)
PrimeLister.exe 15000000000 --no-output --threads 32

:: Export a smaller prime list as text
PrimeLister.exe 1000000 --output PrimeList.txt --cols 10

:: Display command-line options
PrimeLister.exe --help
```

On Linux, use `./primelister` instead of `PrimeLister.exe`. Launch without arguments for interactive input.

| Option | Meaning |
|---|---|
| `N` | Inclusive unsigned integer upper limit |
| `--count` | Count primes without materializing the full sequence |
| `--no-output` | Materialize the sequence in RAM, but do not write a file |
| `--threads T` | Requested thread count; 0 or omission invokes calibration |
| `--output PATH` | Text output path (default: `PrimeList.txt`) |
| `--cols C` | Number of primes per output row (default: 10) |
| `--no-nt` | Disable non-temporal output stores |

**Memory note:** the 15-billion materialization workload requires at least 5.361 GB of logical output alone, plus allocation capacity, sieve state, and other process memory. Count-only mode avoids this output payload. Very large text exports can consume substantial disk space and time.

## Benchmark results

The following tables report medians from the latest matched benchmark campaign (26 November 2026), not a mixture of the best runs across sessions. Rates are billions of primes per second.

| Inclusive limit | Prime count | PrimeLister RAM (32T) | primesieve RAM (32T wrapper) | Ratio | PrimeLister count (32T) | primesieve count (native) | Ratio |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 10,000,000 | 664,579 | 0.072 | 0.069 | 1.05× | 0.070 | 2.497 | 0.03× |
| 25,000,000 | 1,565,927 | 1.881 | 0.843 | 2.23× | 3.976 | 2.352 | 1.69× |
| 60,000,000 | 3,562,115 | 2.339 | 1.733 | 1.35× | 7.477 | 3.561 | 2.10× |
| 150,000,000 | 8,444,396 | 2.852 | 1.758 | 1.62× | 10.233 | 4.495 | 2.28× |
| 400,000,000 | 21,336,326 | 3.509 | 2.302 | 1.52× | 10.591 | 4.220 | 2.51× |
| 1,000,000,000 | 50,847,534 | 4.010 | 2.584 | 1.55× | 9.738 | 4.676 | 2.08× |
| 2,000,000,000 | 98,222,287 | 4.046 | 2.727 | 1.48× | 7.684 | 4.184 | 1.84× |
| 5,000,000,000 | 234,954,223 | 3.693 | 2.494 | 1.48× | 7.190 | 5.523 | 1.30× |
| 10,000,000,000 | 455,052,511 | 3.913 | 2.535 | 1.54× | 7.481 | 5.973 | 1.25× |
| 15,000,000,000 | 670,180,516 | 3.953 | 2.721 | 1.45× | 7.380 | 6.893 | 1.07× |

### Single-thread comparison

Rates are millions of primes per second, median of the same matched session.

| Inclusive limit | PrimeLister v4.2.1 | primesieve native API | Ratio |
|---:|---:|---:|---:|
| 10,000,000 | 568.75 | 703.18 | 0.81× |
| 25,000,000 | 484.16 | 518.18 | 0.93× |
| 60,000,000 | 448.86 | 488.21 | 0.92× |
| 150,000,000 | 413.75 | 449.43 | 0.92× |
| 400,000,000 | 370.25 | 407.53 | 0.91× |
| 1,000,000,000 | 400.08 | 400.96 | 1.00× |
| 2,000,000,000 | 402.06 | 397.71 | 1.01× |
| 5,000,000,000 | 397.92 | 406.35 | 0.98× |
| 10,000,000,000 | 410.51 | 461.92 | 0.89× |
| 15,000,000,000 | 397.22 | 444.57 | 0.89× |

### Interpretation

- Parallel RAM materialization: PrimeLister v4.2.1 exceeds the matched primesieve wrapper at all ten limits by both mean and median throughput.
- Parallel counting: v4.2.1 exceeds the reference median at nine of ten limits. At 15 billion, it wins four of seven rounds; the mean advantage is only 1.9%.
- Single-thread materialization: native primesieve leads at nine of ten limits by median and all ten by mean.
- Small workloads exhibit substantial timing variability. Results characterize the tested hardware and warm-call protocol, not a universal performance ranking or world record.

### Test environment and methodology

| Parameter | Reference configuration |
|---|---|
| CPU | AMD Ryzen 9 9955HX (Zen 5) |
| Cores / threads | 16 / 32 |
| RAM | 32 GB DDR5-5600 |
| OS | Windows 11 |
| Compiler | MSVC 195136257 |
| Reference | Kim Walisch's primesieve 12.18 |
| Limits | 10 million to 15 billion |
| Timed repetitions per configuration | 15 up to 400M; 10 from 1B to 10B; 7 at 15B |
| Measurement order | Fixed-limit, randomized interleaved rounds, seed 42 |

The parallel materialization reference is an explicit OpenMP wrapper around primesieve's native single-threaded generation API, partitioning the range into disjoint intervals and reserving ordered output chunks. Allocation/reservation is timed on both sides. Counting uses the native multithreaded primesieve counting API. Neither implementation is required to concatenate its chunks or write to disk. Warm-ups are excluded and no timed outliers are discarded.

## Scientific report and reproducibility

**Tobias Jung (2026).** *PrimeLister 3.2–4.2.1: From Modulo-6 to Adaptive Modulo-30 Prime Enumeration with Hierarchical Cache Tiling, Persistent Workspaces, and Matched Comparison Against primesieve 12.18.* Technical Report, Revision 3.0, 26 November 2026.

The 24-page report contains 28 tables and five figures, covering the mathematical basis, architectural progression, historical results, all 540 new benchmark configurations, statistical analyses, and limitations. Across three new campaigns:

| Audit item | Total |
|---|---:|
| Timed invocations | 6,588 |
| Warm-up invocations | 810 |
| Aggregate configurations | 540 |
| Independently recalculated summary fields | 7,020 |
| Verified logged kernel hash entries | 18 |

The full pre-flight sequence through one million matched the primesieve reference element by element (78,498 primes). All logged invocations agree in prime count at each limit. These checks do not constitute an elementwise verification of every large output. The statistical audit reconstructs the recorded measurements; it is not an independent hardware rerun.

### Companion package

The following filenames refer to the supplied Revision 3.0 reproducibility archive. If you publish them in this repository, preserve the filenames or update the paths accordingly.

| File or directory | Purpose |
|---|---|
| `PrimeLister_4.2.1.cpp` | Current standalone kernel and CLI |
| `PrimeLister_v*.cpp`, `Primelister4.1.cpp` | Historical implementations |
| `Benchmarker.txt` | Latest C++ head-to-head harness (v3.2.1) |
| `HeadToHead_*` | Original metadata, raw logs and summary tables from three sessions |
| `all_raw.tsv` | All 7,398 logged invocations |
| `all_summary.tsv` | Complete aggregate benchmark data |
| `provenance.tsv` | Source and recorded executable hashes |
| `audit.py`, `audit_results.txt` | Statistical verification script and output |
| `report.tex`, `tables.tex`, `historical.tex`, `make_report.py` | Report generation sources |
| `PrimeLister_Technical_Report_v3.2-4.2.1_Rev3.0.pdf` | Full scientific report |
| `historical_reports/` | Previous report revisions |

### Recalculate benchmark statistics

Extract the complete reproducibility archive and execute from its root:

```bash
python -m pip install pandas numpy matplotlib
python audit.py
python make_report.py
pdflatex report.tex
pdflatex report.tex
```

Report regeneration requires a TeX installation with the packages listed in `report.tex`, including Source Sans Pro. These commands do not execute the C++ hardware benchmarks.

### Rebuild the latest benchmark harness

Build primesieve 12.18 from its upstream source, providing its include directory and static library to the Visual Studio project. Copy `Benchmarker.txt` to `Benchmarker.cpp` and copy `PrimeLister_4.2.1.cpp` to `PrimeLister_v4.2.1.cpp` (the filename expected by the harness). Alternatively configure the `PL_FILE_421` preprocessor macro to refer to the original filename. Keep the six included kernel sources together; compile the harness as a single translation unit, not the kernels as separate project sources. Use Release x64 with `/O2 /Oi /Ot /GL /arch:AVX512 /openmp:llvm /std:c++17` and link against `primesieve_static.lib`.

From the directory containing the source files, run the resulting benchmark executable (example name):

```bat
Benchmarker.exe --quick
Benchmarker.exe --threads 32
```

The first command is a small smoke benchmark; the second runs the default stratified grid. `--reps` overrides the repetition schedule and `--skip-1t` omits single-thread tests. Modified schedules should be documented separately from the published results. Earlier harness variants, historical raw logs from the November 22–23 campaigns, original executables and the exact compiled primesieve binary are not supplied. Exact recreation of those builds therefore requires additional artifacts.

## Citation

If you use PrimeLister or the benchmark data in research, please cite the technical report:

```bibtex
@techreport{Jung2026PrimeLister,
  author = {Jung, Tobias},
  title = {PrimeLister 3.2--4.2.1: From Modulo-6 to Adaptive Modulo-30 Prime Enumeration with Hierarchical Cache Tiling, Persistent Workspaces, and Matched Comparison Against primesieve 12.18},
  year = {2026},
  month = {November},
  type = {Technical Report},
  number = {Revision 3.0},
  pages = {1--24}
}
```

The DOI should be added once the Revision 3.0 Zenodo record is published. Earlier lineage: [PrimeLister v2.9, Zenodo record 18428535](https://zenodo.org/records/18428535).

## Future work

Planned research directions include extending the sieve range beyond 15 billion, testing bucket activation and high-start intervals (which would require an appropriate interval interface), stronger large-output sequence verification, thread scaling, CPU portability, hardware-counter measurements, and independent reproduction of the count-only advantage. These are prospective investigations, not claims of currently implemented features or validated results.

## License

A license for PrimeLister and the research artifacts has not yet been specified in the supplied materials. Until the author publishes explicit terms, do not assume permission to redistribute, modify, or reuse the code. Third-party components retain their respective licenses.

## Author and acknowledgments

**Tobias Jung** · [info@scyrus.de](mailto:info@scyrus.de)

Thanks to Kim Walisch for developing [primesieve](https://github.com/kimwalisch/primesieve), an established high-performance reference for prime sieving. PrimeLister's comparison against primesieve is workload- and hardware-specific and is not an assertion of affiliation or endorsement.

Changes introduced (context-switch CSR work)
-------------------------------------------

- Added custom context-switch CSRs (user + machine) to Spike to record OUT/IN timestamps, count, total/last/min/max/avg cycles, and a control CSR for print-on-read/reset.
- Implemented CSR handling and state in processor core: counters, permission checks, mcycle-based timing, optional print-on-read, and reset on boot.
- Defined CSR encodings in riscv/encoding.h for the new UCTX/MCTX OUT/IN/COUNT/TOTAL/LAST/MIN/MAX/AVG/CTRL registers.
- Added test program tests/ctxsw_test.c that writes control (reset + print), issues two OUT/IN pairs with different delays, then reads and prints the stats.
- Built and installed Spike to ~/riscv and built/installed pk to ~/riscv/riscv64-unknown-elf so payloads run via spike pk using the new CSRs.
- Verified functionality: running spike pk ./ctxsw_test prints the context-switch metrics and the final summary line.

Usage notes
-----------

- To silence the repeated [ctxsw] prints, clear bit0 in CTRL (e.g., write 0x0 or 0x2 depending on whether you want reset).
- CTRL bits: bit0 = print-on-read, bit1 = reset counters. OUT marks switch-out, IN marks switch-in.

Detailed code changes (paths)
-----------------------------

- riscv/encoding.h: Added CSR numbers for UCTX/MCTX OUT/IN/COUNT/TOTAL/LAST/MIN/MAX/AVG/CTRL (0x8C0–0x8C8 and 0x7C0–0x7C8) and wired them into the CSR declarations so Spike recognizes the new registers.
- riscv/processor.h: Added per-hart context-switch fields (count, total, last, min, max, last_out_cycle, outstanding flag, print-on-read flag) and declared helper methods for context CSRs (read/write/permission checks/reset/mark in/out/print).
- riscv/processor.cc: Implemented the logic:
	- reset_context_counters() initializes counters and flags; invoked at boot and reset.
	- ctx_cycles() reads mcycle; ctx_mark_out() records the outgoing cycle; ctx_mark_in() computes delta, updates count/total/last/min/max, clears outstanding.
	- ctx_read()/ctx_write() service CSR reads/writes for the new CSRs; control CSR supports bit0 print-on-read, bit1 reset; stats CSRs are read-only unless explicitly set (noop for most writes).
	- ctx_verify_permissions() restricts UCTX to U-mode and MCTX to M-mode; hooked into get_csr/put_csr to intercept accesses.
	- ctx_maybe_print() emits [ctxsw] count=… total=… last=… min=… max=… avg=… pending=… when print-on-read is set.
- tests/ctxsw_test.c: Uses CSRW/CSRR immediates to the new CSRs. Sequence: write CTRL=0x3 (reset+print), OUT, delay, IN (twice with different delays), then read and printf count/total/last/min/max/avg. The print-on-read bit causes the repeated [ctxsw] lines; clearing bit0 will suppress them.

Build and run steps
-------------------

- Build/install Spike with the new CSRs (done): cd spike-sim-fyp/build && make install to prefix ~/riscv.
- Build/install pk so payloads run under Spike: cd ~/riscv-pk/build && ../configure --prefix=$HOME/riscv --host=riscv64-unknown-elf && make && make install.
- Build the test: cd tests && riscv64-unknown-elf-gcc -O0 -march=rv64gc -mabi=lp64 -static ctxsw_test.c -o ctxsw_test.
- Run: spike pk ./ctxsw_test (ensure PATH includes ~/riscv/bin and ~/riscv/riscv64-unknown-elf/bin). Expect [ctxsw] prints (if bit0 set) plus final summary.

Control CSR reference
---------------------

- CTRL bits: bit0 = print-on-read, bit1 = reset counters; other bits reserved.
- Typical writes: 0x3 reset+print; 0x2 reset without print; 0x0 leave counters intact and no print.
- OUT/IN writes mark switch boundaries using mcycle timestamps; stats computed on IN.

Representative code snippets
---------------------------

Added CSR encodings (user + machine):

```c
// riscv/encoding.h
#define CSR_UCTX_OUT   0x8c0
#define CSR_UCTX_IN    0x8c1
#define CSR_UCTX_COUNT 0x8c2
#define CSR_UCTX_TOTAL 0x8c3
#define CSR_UCTX_LAST  0x8c4
#define CSR_UCTX_MIN   0x8c5
#define CSR_UCTX_MAX   0x8c6
#define CSR_UCTX_AVG   0x8c7
#define CSR_UCTX_CTRL  0x8c8
// ...mirrored at 0x7c0-0x7c8 for M-mode
```

Processor state and helpers:

```c
// riscv/processor.h (fields)
reg_t ctx_switch_count, ctx_total_cycles, ctx_last_cycles;
reg_t ctx_min_cycles, ctx_max_cycles, ctx_last_out_cycle;
bool ctx_outstanding, ctx_print_on_read;

// riscv/processor.cc (core logic)
void processor_t::reset_context_counters() {
	ctx_switch_count = ctx_total_cycles = ctx_last_cycles = 0;
	ctx_min_cycles = std::numeric_limits<reg_t>::max();
	ctx_max_cycles = ctx_last_out_cycle = 0;
	ctx_outstanding = ctx_print_on_read = false;
}

void processor_t::ctx_mark_in(reg_t cycle) {
	if (!ctx_outstanding) return; // ignore stray IN
	reg_t delta = cycle - ctx_last_out_cycle;
	ctx_last_cycles = delta;
	ctx_total_cycles += delta;
	ctx_switch_count++;
	ctx_max_cycles = std::max(ctx_max_cycles, delta);
	ctx_min_cycles = std::min(ctx_min_cycles, delta);
	ctx_outstanding = false;
}

void processor_t::ctx_write(reg_t which, reg_t val, bool peek) {
	if (peek) return; // no side effects on peek
	if (ctx_is_control_csr(which)) {
		if (val & 0x2) reset_context_counters();
		ctx_print_on_read = val & 0x1;
		return;
	}
	switch (which) {
		case CSR_UCTX_OUT: case CSR_MCTX_OUT: ctx_mark_out(ctx_cycles()); break;
		case CSR_UCTX_IN:  case CSR_MCTX_IN:  ctx_mark_in(ctx_cycles());  break;
		default: break; // stats writes ignored
	}
}
```

Test program exercising the CSRs:

```c
// tests/ctxsw_test.c
CSRW_IMM(CSR_UCTX_CTRL, 0x3); // reset + print-on-read
CSRW_IMM(CSR_UCTX_OUT, 0); spin_cycles(1000); CSRW_IMM(CSR_UCTX_IN, 0);
CSRW_IMM(CSR_UCTX_OUT, 0); spin_cycles(5000); CSRW_IMM(CSR_UCTX_IN, 0);
uint64_t count = CSRR_IMM(CSR_UCTX_COUNT);
uint64_t total = CSRR_IMM(CSR_UCTX_TOTAL);
uint64_t last  = CSRR_IMM(CSR_UCTX_LAST);
uint64_t min   = CSRR_IMM(CSR_UCTX_MIN);
uint64_t max   = CSRR_IMM(CSR_UCTX_MAX);
uint64_t avg   = CSRR_IMM(CSR_UCTX_AVG);
printf("ctx count=%llu total=%llu last=%llu min=%llu max=%llu avg=%llu\n",
			 (unsigned long long)count, (unsigned long long)total,
			 (unsigned long long)last,  (unsigned long long)min,
			 (unsigned long long)max,   (unsigned long long)avg);
```

Verified run (with local Spike + pk and hard-float toolchain):

```
cd /home/kavindu/spike-sim-fyp/tests
export PATH=$HOME/riscv/bin:/opt/riscv-elf/bin:/opt/riscv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
which riscv64-unknown-elf-gcc  # /opt/riscv-elf/bin/riscv64-unknown-elf-gcc
riscv64-unknown-elf-gcc -O0 -march=rv64gc -mabi=lp64 -static ctxsw_test.c -o ctxsw_test
spike $HOME/riscv/riscv64-unknown-elf/bin/pk ./ctxsw_test
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
ctx count=2 total=24039 last=20020 min=4019 max=20020 avg=12019
```

End-to-end build/run checklist (avoid errors)
---------------------------------------------

- Install deps (Debian/Ubuntu): sudo apt install build-essential python3 device-tree-compiler libboost-dev libboost-system-dev libboost-filesystem-dev libboost-thread-dev
- Build Spike clean:
	1) cd /home/kavindu/spike-sim-fyp && rm -rf build && mkdir build && cd build
	2) export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
	3) ../configure --prefix=$HOME/riscv
	4) make -j$(nproc)
	5) make install
- Build pk (proxy kernel) with hard-float toolchain:
	1) cd /home/kavindu/riscv-pk && mkdir -p build && cd build
	2) export PATH=$HOME/riscv/bin:/opt/riscv-elf/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
	3) ../configure --prefix=$HOME/riscv --host=riscv64-unknown-elf
	4) make -j$(nproc) && make install
- Set PATH for builds/runs (prefer local Spike/pk and /opt hard-float GCC):
	export PATH=$HOME/riscv/bin:/opt/riscv-elf/bin:/opt/riscv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
	which spike -> $HOME/riscv/bin/spike; which riscv64-unknown-elf-gcc -> /opt/riscv-elf/bin/riscv64-unknown-elf-gcc
- Build test:
	cd /home/kavindu/spike-sim-fyp/tests && riscv64-unknown-elf-gcc -O0 -march=rv64gc -mabi=lp64 -static ctxsw_test.c -o ctxsw_test
	(If linker complains, drop -static or re-check PATH to avoid /usr/bin/riscv64-unknown-elf-gcc.)
- Run test:
	spike $HOME/riscv/riscv64-unknown-elf/bin/pk ./ctxsw_test
Changes introduced (context-switch CSR work)
------------------------------------------

- Added custom context-switch CSRs (user + machine) to Spike to record OUT/IN timestamps, count, total/last/min/max/avg cycles, and a control CSR for print-on-read/reset.
- Implemented CSR handling and state in processor core: counters, permission checks, mcycle-based timing, optional print-on-read, and reset on boot.
- Defined CSR encodings in riscv/encoding.h for the new UCTX/MCTX OUT/IN/COUNT/TOTAL/LAST/MIN/MAX/AVG/CTRL registers.
- Added test program tests/ctxsw_test.c that writes control (reset + print), issues two OUT/IN pairs with different delays, then reads and prints the stats.
- Built and installed Spike to ~/riscv and built/installed pk to ~/riscv/riscv64-unknown-elf so payloads run via `spike pk` using the new CSRs.
- Verified functionality: running `spike pk ./ctxsw_test` prints the context-switch metrics and the final summary line.

Usage notes
-----------

- To silence the repeated `[ctxsw]` prints, clear bit0 in CTRL (e.g., write 0x0 or 0x2 depending on whether you want reset).
- CTRL bits: bit0=print-on-read, bit1=reset counters. OUT marks switch-out, IN marks switch-in.

Detailed code changes (paths)
-----------------------------

- riscv/encoding.h: Added CSR numbers for UCTX/MCTX OUT/IN/COUNT/TOTAL/LAST/MIN/MAX/AVG/CTRL (0x8C0–0x8C8 and 0x7C0–0x7C8) and wired them into the CSR declarations so Spike recognizes the new registers.
- riscv/processor.h: Added per-hart context-switch fields (count, total, last, min, max, last_out_cycle, outstanding flag, print-on-read flag) and declared helper methods for context CSRs (read/write/permission checks/reset/mark in/out/print).
- riscv/processor.cc: Implemented the logic:
	- reset_context_counters() initializes counters and flags; invoked at boot and reset.
	- ctx_cycles() reads mcycle; ctx_mark_out() records the outgoing cycle; ctx_mark_in() computes delta, updates count/total/last/min/max, clears outstanding.
	- ctx_read()/ctx_write() service CSR reads/writes for the new CSRs; control CSR supports bit0 print-on-read, bit1 reset; stats CSRs are read-only unless explicitly set (noop for most writes).
	- ctx_verify_permissions() restricts UCTX to U-mode and MCTX to M-mode; hooked into get_csr/put_csr to intercept accesses.
	- ctx_maybe_print() emits `[ctxsw] count=… total=… last=… min=… max=… avg=… pending=…` when print-on-read is set.
- tests/ctxsw_test.c: Uses CSRW/CSRR immediates to the new CSRs. Sequence: write CTRL=0x3 (reset+print), OUT, delay, IN (twice with different delays), then read and printf count/total/last/min/max/avg. The print-on-read bit causes the repeated `[ctxsw]` lines; clearing bit0 will suppress them.

Build and run steps
-------------------

- Build/install Spike with the new CSRs (done): `cd spike-sim-fyp/build && make install` to prefix ~/riscv.
- Build/install pk so payloads run under Spike: `cd ~/riscv-pk/build && ../configure --prefix=$HOME/riscv --host=riscv64-unknown-elf && make && make install`.
- Build the test: `cd tests && riscv64-unknown-elf-gcc -O0 -march=rv64gc -mabi=lp64 -static ctxsw_test.c -o ctxsw_test`.
- Run: `spike pk ./ctxsw_test` (ensure PATH includes ~/riscv/bin and ~/riscv/riscv64-unknown-elf/bin). Expect `[ctxsw]` prints (if bit0 set) plus final summary.

Control CSR reference
---------------------

- CTRL bits: bit0=print-on-read, bit1=reset counters; other bits reserved.
- Typical writes: 0x3 reset+print; 0x2 reset without print; 0x0 leave counters intact and no print.
- OUT/IN writes mark switch boundaries using mcycle timestamps; stats computed on IN.

Representative code snippets
---------------------------

Added CSR encodings (user + machine):

```c
// riscv/encoding.h
#define CSR_UCTX_OUT   0x8c0
#define CSR_UCTX_IN    0x8c1
#define CSR_UCTX_COUNT 0x8c2
#define CSR_UCTX_TOTAL 0x8c3
#define CSR_UCTX_LAST  0x8c4
#define CSR_UCTX_MIN   0x8c5
#define CSR_UCTX_MAX   0x8c6
#define CSR_UCTX_AVG   0x8c7
#define CSR_UCTX_CTRL  0x8c8
// ...mirrored at 0x7c0-0x7c8 for M-mode
```

Processor state and helpers:

```c
// riscv/processor.h (fields)
reg_t ctx_switch_count, ctx_total_cycles, ctx_last_cycles;
reg_t ctx_min_cycles, ctx_max_cycles, ctx_last_out_cycle;
bool ctx_outstanding, ctx_print_on_read;

// riscv/processor.cc (core logic)
void processor_t::reset_context_counters() {
	ctx_switch_count = ctx_total_cycles = ctx_last_cycles = 0;
	ctx_min_cycles = std::numeric_limits<reg_t>::max();
	ctx_max_cycles = ctx_last_out_cycle = 0;
	ctx_outstanding = ctx_print_on_read = false;
}

void processor_t::ctx_mark_in(reg_t cycle) {
	if (!ctx_outstanding) return; // ignore stray IN
	reg_t delta = cycle - ctx_last_out_cycle;
	ctx_last_cycles = delta;
	ctx_total_cycles += delta;
	ctx_switch_count++;
	ctx_max_cycles = std::max(ctx_max_cycles, delta);
	ctx_min_cycles = std::min(ctx_min_cycles, delta);
	ctx_outstanding = false;
}

void processor_t::ctx_write(reg_t which, reg_t val, bool peek) {
	if (peek) return; // no side effects on peek
	if (ctx_is_control_csr(which)) {
		if (val & 0x2) reset_context_counters();
		ctx_print_on_read = val & 0x1;
		return;
	}
	switch (which) {
		case CSR_UCTX_OUT: case CSR_MCTX_OUT: ctx_mark_out(ctx_cycles()); break;
		case CSR_UCTX_IN:  case CSR_MCTX_IN:  ctx_mark_in(ctx_cycles());  break;
		default: /* stats writes ignored */ break;
	}
}
```

Test program exercising the CSRs:

```c
// tests/ctxsw_test.c
CSRW_IMM(CSR_UCTX_CTRL, 0x3); // reset + print-on-read
CSRW_IMM(CSR_UCTX_OUT, 0); spin_cycles(1000); CSRW_IMM(CSR_UCTX_IN, 0);
CSRW_IMM(CSR_UCTX_OUT, 0); spin_cycles(5000); CSRW_IMM(CSR_UCTX_IN, 0);
uint64_t count = CSRR_IMM(CSR_UCTX_COUNT);
uint64_t total = CSRR_IMM(CSR_UCTX_TOTAL);
uint64_t last  = CSRR_IMM(CSR_UCTX_LAST);
uint64_t min   = CSRR_IMM(CSR_UCTX_MIN);
uint64_t max   = CSRR_IMM(CSR_UCTX_MAX);
uint64_t avg   = CSRR_IMM(CSR_UCTX_AVG);
printf("ctx count=%llu total=%llu last=%llu min=%llu max=%llu avg=%llu\n",
			 (unsigned long long)count, (unsigned long long)total,
			 (unsigned long long)last,  (unsigned long long)min,
			 (unsigned long long)max,   (unsigned long long)avg);
```

Verified run (with local Spike + pk and hard-float toolchain):

```
cd /home/kavindu/spike-sim-fyp/tests
export PATH=$HOME/riscv/bin:/opt/riscv-elf/bin:/opt/riscv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
which riscv64-unknown-elf-gcc  # /opt/riscv-elf/bin/riscv64-unknown-elf-gcc
riscv64-unknown-elf-gcc -O0 -march=rv64gc -mabi=lp64 -static ctxsw_test.c -o ctxsw_test
spike $HOME/riscv/riscv64-unknown-elf/bin/pk ./ctxsw_test
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
[ctxsw] count=2 total=24039 last=20020 min=4019 max=20020 avg=12019 pending=0
ctx count=2 total=24039 last=20020 min=4019 max=20020 avg=12019
```

End-to-end build/run checklist (avoid errors)
---------------------------------------------

- Install deps (Debian/Ubuntu): `sudo apt install build-essential python3 device-tree-compiler libboost-dev libboost-system-dev libboost-filesystem-dev libboost-thread-dev`
- Build Spike clean:
	1) `cd /home/kavindu/spike-sim-fyp && rm -rf build && mkdir build && cd build`
	2) `export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
	3) `../configure --prefix=$HOME/riscv`
	4) `make -j$(nproc)`
	5) `make install`
- Build pk (proxy kernel) with hard-float toolchain:
	1) `cd /home/kavindu/riscv-pk && mkdir -p build && cd build`
	2) `export PATH=$HOME/riscv/bin:/opt/riscv-elf/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
	3) `../configure --prefix=$HOME/riscv --host=riscv64-unknown-elf`
	4) `make -j$(nproc) && make install`
- Set PATH for builds/runs (prefer local Spike/pk and /opt hard-float GCC):
	`export PATH=$HOME/riscv/bin:/opt/riscv-elf/bin:/opt/riscv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
	`which spike` -> `$HOME/riscv/bin/spike`; `which riscv64-unknown-elf-gcc` -> `/opt/riscv-elf/bin/riscv64-unknown-elf-gcc`
- Build test:
	`cd /home/kavindu/spike-sim-fyp/tests && riscv64-unknown-elf-gcc -O0 -march=rv64gc -mabi=lp64 -static ctxsw_test.c -o ctxsw_test`
	(If linker complains, drop `-static` or re-check PATH to avoid `/usr/bin/riscv64-unknown-elf-gcc`.)
- Run test:
	`spike $HOME/riscv/riscv64-unknown-elf/bin/pk ./ctxsw_test`

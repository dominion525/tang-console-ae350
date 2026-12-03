# AE350 Hazard3 Version and Tang Console Board Design

[日本語](README.ja.md)

This repository runs AE350 (Andes A25), the RISC-V hard core built into the Gowin GW5AST-138, both in simulation and on real hardware.

Two things get in the way of building circuits and programs that use AE350.
Gowin's simulation model of AE350 only declares the ports and does not simulate anything.
Running the real AE350 also takes several settings that the documentation alone does not make clear (see "Settings required to run the real AE350").

For simulation, this repository uses a circuit that has the same ports as AE350 and runs the Hazard3 RISC-V core inside (the Hazard3 version).
On the board, it runs the real AE350 on a Tang Console 138K with a design that includes those settings.
Because the Hazard3 version and the real AE350 have the same ports, the same peripheral circuits connect to both, and the same programs run on both.

On the board, UART input and output with program upload (the loader), external memory (SDRAM and DDR3), and HDMI output are available.

It consists of two parts.

- **Hazard3 version** (`rtl/AE350_SOC.v`): the circuit used in place of Gowin's `AE350_SOC` primitive in simulation.
  It can also run in the FPGA fabric (`CPU=hazard3`).
  Its bus behavior, address map, PLIC and PLMT, and clock domain crossings follow the documentation and measurements taken on real hardware.
- **Board design** (`board/tang_console/`): runs the real AE350 on a Tang Console 138K.
  In the default build, a program on the CPU reads register values and prints them over the UART.
  Build options add the following, in combination.
  - **Loader**: receives a program over the UART and runs it from external memory (see "Loader").
  - **External memory**: DDR_H* is connected to the SDRAM on the baseboard by default.
    It can be switched to the DDR3 on the SOM, with either the Gowin IP or LiteDRAM as the controller (see "Running on the board", "DDR3 build", and "LiteDRAM build").
  - **HDMI output**: outputs a test pattern.
    The SDRAM build can also display a frame buffer drawn by the CPU (see "HDMI output").

## Repository layout

| Directory                      | Contents                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rtl/`                         | Hazard3 version: AE350_SOC.v, ae350_fabric.v, ae350_plic.v, ae350_plmt.v, ae350_reset_sync.v                                                                                                                                                                                                                                                                          |
|                                | Fabric-side circuits: apb_uart.v, uart_reset_seq.v, apb_gpint.v, apb_paddr_probe.v, apb_reg_slice.v, ahb_reg_slice.v, ahb_sram.v, ahb_rom.v, reset_gen.v                                                                                                                                                                                                              |
|                                | External memory bridges and controllers: ahb_sdram.v, sdram_ctrl_hs.v, sdram_io.v (SDRAM build), ahb_ddr3.v (DDR3 build), ahb_litedram.v (LiteDRAM build)                                                                                                                                                                                                             |
|                                | HDMI output: hdmi_test_pattern.v, hdmi_audio_tone.v, fb_display.v, fb_sdram_reader.v                                                                                                                                                                                                                                                                                  |
| `rtl/vendor/`                  | Third-party circuits: hdmi (hdl-util/hdmi) and verilog-uart. Each README lists the source and the changes                                                                                                                                                                                                                                                             |
| `tb/`                          | shell_top.v (the top level that connects AE350_SOC to the fabric-side circuits; used both in simulation and on the board) and tb_mem.v (the testbench that runs programs)                                                                                                                                                                                             |
|                                | Memory and I/O models: ahb_rom_model.v, ahb_ddr_model.v, sdram_hs_path.v, gowin_io_models.v, vendor/zeitlos/sdram_model.v (the SDRAM model)                                                                                                                                                                                                                           |
|                                | Unit tests: plic_tb.v, sram_tb.v, sdram_tb.v, sdram_io_tb.v, sdram_pll_tb.v, uart_reset_seq_tb.v, hdmi_tb.sv, fb_display_tb.sv                                                                                                                                                                                                                                        |
| `sw/`                          | Test programs for simulation: stage2_test.c to stage5_test.c (with their expected output), fb_test.c, bench.c                                                                                                                                                                                                                                                         |
|                                | Programs that read values on the board: probe.c, fetch_probe.c, time_probe.c                                                                                                                                                                                                                                                                                          |
|                                | The loader and programs sent with it: loader.c, hello.c, mem_bench.c, ddr3_check.c, sdram_hang.c, sdram_min.c, fb_demo.c, fb_animate.c, coremark/ (the CoreMark port)                                                                                                                                                                                                 |
|                                | Shared parts: start.S, syscalls.c, trap.c, headers (uart.h, irq.h, trap.h, fb.h), and linker scripts (ae350.ld, board.ld, ilm.ld, sdram.ld)                                                                                                                                                                                                                           |
| `board/tang_console/`          | Board top level (top.v), PLLs (ae350_pll.v, sdram_pll.v, hdmi_pll.v), pin constraints (top.cst, hdmi.cst), timing constraints (top.sdc and make_sdc_*.rb), build scripts (build.sh, build.tcl, and retime_litedram_stop.rb, which re-registers the signal that stops the DDR3 clock in the generated LiteDRAM controller), and the monitor circuit (ae350_observer.v) |
| `board/tang_console/ddr3/`     | IP configuration, PLL, and pin constraints for the DDR3 build (sources are listed in [board/tang_console/ddr3/README.md](board/tang_console/ddr3/README.md))                                                                                                                                                                                                          |
| `board/tang_console/litedram/` | Configuration (tang_console.yml) and pin constraints (ddram.cst) for the LiteDRAM build                                                                                                                                                                                                                                                                               |
| `hazard3/`                     | Hazard3 v1.1.1 RTL (changes are listed in [hazard3/README.md](hazard3/README.md))                                                                                                                                                                                                                                                                                     |
| `tools/`                       | Port comparison (check_ports.rb), lint and coverage settings (lint.vlt, coverage.vlt), hex conversion (bin2hex.rb), UART access and program upload (ae350_uart.rb, ae350_load.rb), test helpers (loader_test.rb, test_ae350_uart.rb), and generators that work from Gowin's models (gowin_pll_stub.rb, prim_sim_gw5a.rb)                                              |

## Simulation

Simulation uses Verilator 5.052, Icarus Verilog 13.0, riscv64-elf-gcc, and newlib.
Pass the newlib location with `NEWLIB`; there is no default.

The port comparison with the primitive, the lint of the board design, and the SDRAM PLL test use the simulation models (`simlib`) that come with Gowin EDA.
Pass their location with `GOWIN_PRIM` (the path to `gw5a/prim_sim.v`) and `GOWIN_SIMLIB` (the `simlib` directory).
The defaults point inside `/Applications/GowinIDE.app` on macOS.

| Command                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `make check`           | Compare ports with the primitive, run lint, and parse the sources with iverilog                                                                                                                                                                                                                                                                                                                                                                    |
| `make test`            | Run all of the following tests (the loader tests take a few minutes): the test programs stage2 to stage5 (with and without wait states, random wait states, clock ratio combinations, reset during execution, and the SDRAM path); unit tests of the PLIC, the RAM, the SDRAM controller, the SDRAM I/O, and the SDRAM PLL; the four tests in the table in "Loader tests"; and the HDMI and frame buffer tests (the last three rows of this table) |
| `make test-iverilog`   | Run the test programs with 4-state simulation                                                                                                                                                                                                                                                                                                                                                                                                      |
| `make coverage`        | Coverage                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `make run-probe`       | Run the probe program on the Hazard3 version (with the SDRAM path)                                                                                                                                                                                                                                                                                                                                                                                 |
| `make bench`           | Measure the CPU cycles per read or write for each kind of transfer on the Hazard3 version (`sw/bench.c`; for comparing bus designs before and after a change, with no pass or fail)                                                                                                                                                                                                                                                                |
| `make coremark-sim`    | Run one iteration of CoreMark on the Hazard3 version and check that the three CRCs are correct (not part of `make test`, because fetching CoreMark needs the network)                                                                                                                                                                                                                                                                              |
| `make test-hdmi`       | Decode and check the TMDS values from the HDMI output circuit (see "HDMI output")                                                                                                                                                                                                                                                                                                                                                                  |
| `make test-fb-display` | Connect the frame buffer display circuit to the HDMI output circuit and the SDRAM model, and check 13 frames (see "HDMI output")                                                                                                                                                                                                                                                                                                                   |
| `make test-fb`         | Check that a frame buffer drawn by the Hazard3 CPU is displayed (see "HDMI output")                                                                                                                                                                                                                                                                                                                                                                |

### Building newlib (first time only)

To build the programs that use newlib (stage3_test to stage5_test, hello, ddr3_check, mem_bench, CoreMark, and others), set `NEWLIB` to the newlib location, for example `make test NEWLIB=<prefix>/riscv64-elf`.
Without it, the build stops at the first program that needs newlib.
The tested version is 4.6.0.20260123, built for the same target as Homebrew's riscv64-elf-gcc.
The tarball does not include the libgloss manual (porting.info), and generating it requires makeinfo (texinfo), so `MAKEINFO=true` skips the manual.
The libraries themselves are not affected.

    curl -O https://sourceware.org/pub/newlib/newlib-4.6.0.20260123.tar.gz
    tar xf newlib-4.6.0.20260123.tar.gz
    mkdir newlib-build && cd newlib-build
    ../newlib-4.6.0.20260123/configure --target=riscv64-elf --prefix=<prefix> \
        --enable-newlib-io-long-double --enable-newlib-io-long-long --enable-newlib-io-c99-formats \
        --enable-newlib-register-fini CFLAGS_FOR_TARGET="-Os -mcmodel=medany"
    make MAKEINFO=true && make install MAKEINFO=true

## Running on the board

    sh board/tang_console/build.sh
    openFPGALoader -b tangconsole build/board/ae350_probe/impl/pnr/ae350_probe.fs

The design is built with Gowin EDA Education 1.9.11.03 for chip revision B.
**It has been verified only on a Tang Console 138K with chip revision B.**
Boards with chip revision C have not been tested.
To try it on a revision C board, change `-device_version` in `board/tang_console/build.tcl` to C before building.
For the DDR3 build, also change the DDR3 IP and PLL settings to C (see "Generating the IP").

In the default build, the ROM is block RAM holding `sw/probe.c`, and data and stack are placed in the DLM inside AE350.
Neither code nor data is placed in external memory.

DDR_H* is connected to the SDRAM on the baseboard (32 MB).
The SDRAM controller is `rtl/sdram_ctrl_hs.v` with `rtl/sdram_io.v`, running at 166.7 MHz.
Below, a build with SDRAM behind DDR_H* is called the **SDRAM build**.

In the SDRAM build, DDR_CLK is 100 MHz (`DDR_DIV` in `build.sh`; `DDR_DIV=16` gives 50 MHz).
Gowin's manual (MUG1031, Table 4-1) gives DDR_CLK as less than 200 MHz and asynchronous to the other clocks.
The Hazard3 SDRAM builds (`CPU=hazard3` and `CPU=hazard3-fast`) also meet timing with a 100 MHz DDR_CLK, and hello and `mem_bench` ran on the board.
The DDR3 and LiteDRAM builds use a 50 MHz DDR_CLK.

Output appears on the second USB serial port (`/dev/cu.usbserial-<number>1` on macOS) at 1,250,000 bps.
The macOS `stty` command does not accept rates above 230400 bps, so the scripts that talk to the UART (`tools/ae350_uart.rb` and `tools/ae350_load.rb`) set the rate with the macOS `IOSSIOSPEED` call while the port is open.
As a result, these two scripts run only on macOS.

Use `tools/ae350_uart.rb` to read the output.
The script prints whatever it receives and sends keyboard input to the board.
It exits after the given number of seconds, or on Ctrl-C if no duration is given.
The probe program prints its values again each time it receives a character, so send one character to read them from the beginning.
For about 10 seconds after start-up, however, the program is measuring time and does not accept characters, so to read everything right after programming the board, wait about 15 seconds as shown below.

    printf x | ruby tools/ae350_uart.rb /dev/cu.usbserial-<number>1 15

If the CPU stops printing for more than 0.1 s, the monitor circuit (`board/tang_console/ae350_observer.v`) prints the following line on its own, without the CPU.

    OBS lk=<PLL lock> rs=<reset released> hr=<HRESETN> pr=<PRESETN> rom=<ROM_H* read count> ra=<last address>
        apb=<APB_P* transfer count> pa=<last PADDR> tx=<characters sent by the CPU> c=<last character> m=<other outputs>

### Settings required to run the real AE350

- **CORE_CLK PLL placement**: Place the PLL that generates CORE_CLK at `PLL_R[0]`.
  AE350's CORE_CLK is supplied over dedicated routing from clkout1 of `PLL_R[0]` (Gowin MUG1031, section 8.4).
  Without this placement, synthesis and place-and-route complete without warnings, but AE350 holds HRESETN and PRESETN at 0 and never fetches an instruction.
  The placement is set with `INS_LOC "u_pll/u_pll_s8" PLL_R[0];` in `top.cst` (instance names get an `_s` suffix after synthesis).
- **JTAG inputs**: When JTAG is not used, tie `DBG_TCK`, `TMS_IN`, and `TRST_IN` to 1 and `TDI_IN` to 0.
  Tie `POR_N` to 1 and apply reset only through `HW_RSTN` (the same values as LiteX's gowin_ae350).
- **Registers on `APB_P*` and `EXTS_H*`**: Insert registers on `APB_P*` and `EXTS_H*`.
  AE350 sits at the edge of the FPGA (R0C160), and routing alone takes about 4 ns each way.
  A path that leaves AE350, passes through fabric logic, and returns to AE350 does not meet timing at 100 MHz.
  Without the registers, UART writes over `APB_P*` stalled partway through.
  In addition to the registers, the `EXTS_H*` slices are placed near AE350 with `GRP_LOC`.
  For the `ROM=loader` build (SDRAM build), place-and-route reported AHB_CLK at 106.4 MHz and APB_CLK at 130.3 MHz.
  These figures were measured with a 50 MHz DDR_CLK, before the write buffer was added.
  They vary with the build options and placement.

### SDRAM build bridge (`rtl/ahb_sdram.v`)

- A read fetches the 16-byte line that contains the address from the SDRAM and returns it on DDR_H*.
  Transfers are handled one at a time.
- A write completes as soon as it enters a 16-entry write buffer (an asynchronous FIFO from the DDR_CLK side to the SDRAM clock side).
  While 12 or fewer entries are in use, the write is accepted with no wait states; with 13 or more, wait states are inserted, and when the buffer is full, the write waits until an entry frees up.
- The asynchronous FIFO passes Gray-coded pointers to the other clock through two flip-flops (Cummings' scheme).
  The routing skew between the pointer bits is not constrained (see the comment on the `set_clock_groups` line in `board/tang_console/top.sdc`).
  It is left unconstrained because Gowin's tools do not support the usual way to bound it.
  The usual way is `set_max_delay -datapath_only`, but Gowin's `set_max_delay` has no `-datapath_only` option, and `set_clock_groups` takes precedence over it on the same path (Gowin SUG940).
  The multi-bit values that the display circuit (`rtl/fb_display.v`) passes along with a toggle (the CTRL and FB_BASE pair, and the request address) are not constrained either, for the same reason.
  The receiving side takes the value after it has received the toggle through two flip-flops, so it works as long as the skew is smaller than two periods of the receiving clock.
- Consecutive writes to the same 8 bytes are combined into one SDRAM write.
  The combined entry goes into the buffer when a write to different 8 bytes arrives, when a read arrives, or when no write arrives for 16 DDR_CLK cycles.
- A read waits until the buffer is empty (the earlier writes have reached the SDRAM).
  A later read therefore never disagrees with an earlier write.
- A circuit that reads the SDRAM directly (the frame buffer display circuit) can read ahead of writes still in the buffer (see `fb_sync()` in "HDMI output").

Cycles per access, measured with `sw/mem_bench.c` with the data cache off.
Cycles are counted in the AE350 CPU clock (800 MHz), and DDR_CLK is 100 MHz.

| Access                    | Cycles (time)  |
| ------------------------- | -------------- |
| Sequential write          | 32.0 (40 ns)   |
| Sequential read           | 256.4 (320 ns) |
| Random read (4 KB stride) | 256.4 (320 ns) |

Before the write buffer (DDR_CLK 50 MHz), a write took 96.5 (121 ns) and a read took 320 (400 ns).

### Values read on the board

| Item                    | Value                                                                                                                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPU identification      | mvendorid 0x31e, marchid 0x80000a25, mimpid 0x160                                                                                                                                              |
| misa                    | 0x4094312d (RV32 IMAFDC + N, S, U, X)                                                                                                                                                          |
| ILM and DLM             | 0xA000_0000 and 0xA020_0000, enabled out of reset                                                                                                                                              |
| Cache state after reset | mcache_ctl 0 (disabled)                                                                                                                                                                        |
| mcycle and mtime        | mcycle runs at 800 MHz and mtime at 100 MHz (clocked by AHB_CLK)                                                                                                                               |
| PLIC                    | 2 targets (0 is MEIP, 1 is SEIP), 31 sources, priorities 0 to 3, all sources level-triggered. Claims are filtered by the threshold, and complete takes effect even when the source is disabled |
| GP_INT                  | GP_INT[0] maps to source 4, and GP_INT[1] to GP_INT[15] map to sources 11 to 25                                                                                                                |
| APB_P* PADDR            | Every address from 0xF800_0000 upward appears. Byte and halfword accesses are aligned to 4 bytes, and PWDATA carries data only in the byte lanes being written                                 |

The Hazard3 version follows these values.
Because its CPU is Hazard3, however, it differs from the real AE350 in the following ways.

- It has no caches, no F or D extension, and no S mode (misa holds Hazard3's value, and PLIC target 1 is not connected to the CPU).
- It has no Andes-specific CSRs such as milmb, mdlmb, mcache_ctl, and mmisc_ctl (accessing them raises an illegal instruction exception).
- Instruction fetch speed and bus wait cycles differ.

## Loader (sending a program over the UART and running it from external memory)

With the loader (`sw/loader.c`, 2,001 bytes) in the ROM, programs can be sent over the UART and run without burning them into the 16 KB ROM.
The destination is either the external memory behind DDR_H* (the 32 MB SDRAM0 on the baseboard in the SDRAM build, or the 1 GB DDR3 on the SOM in the DDR3 build) or the ILM.
Programs can be sent repeatedly, overwriting the previous one, without rebuilding the bitstream.

    ROM=loader sh board/tang_console/build.sh build/board-loader
    openFPGALoader -b tangconsole build/board-loader/ae350_probe/impl/pnr/ae350_probe.fs
    make build/hello.bin
    ruby tools/ae350_load.rb /dev/cu.usbserial-<number>1 build/hello.bin

`ae350_load.rb` resets AE350 into the loader with the UART reset sequence, sends the program, verifies the length and CRC-32, and runs the program if they match.
It then prints the UART output and sends keyboard input.
It exits when the program returns to the loader, or on Ctrl-C.
The UART runs at 1,250,000 bps (for how the rate is set, see "Running on the board").
Builds with the loader in ROM do not include the monitor circuit.

### Commands and responses

Each command is a single line of text, with addresses and lengths written as 8 hexadecimal digits.
Responses end with `\r\n`.

| Host to loader                           | Loader to host                                        |
| ---------------------------------------- | ----------------------------------------------------- |
| (at power-on, or when a program returns) | `READY ae350 loader`                                  |
| `load <address> <length>`                | `GO` (ready to receive), `ERR range`, or `ERR syntax` |
| Data (length bytes)                      | `OK <length> <CRC-32>`, `ERR timeout`, or `ERR uart`  |
| `run <address>`                          | `RUN <address>` (followed by the program's output)    |
| Anything else                            | `ERR command`                                         |

- Send the data only after receiving `GO`, so that rejected data is not interpreted as commands.
- If the address and length do not fit within the external memory or the ILM (0xA000_0000 to 0xA000_FFFF), the loader returns `ERR range`.
  The loader determines the external memory size at start-up by reading 0x0200_0000 (an exception means the SDRAM build with 32 MB; otherwise it is the DDR3 build with 1 GB).
- The CRC-32 in `OK` is computed over the data read back from external memory after writing.
  It matches zlib's CRC-32, so Ruby's `Zlib.crc32` can verify it.
- If the next byte of data does not arrive within 1 second, the loader returns `ERR timeout`.
  If the receive buffer overflows during reception, or a character with a 0 stop bit is discarded, it returns `ERR uart`.
  In both cases it goes back to waiting for a command.
- During reception, the data cache is disabled and data is written directly to external memory.
  `run` executes `fence` and `fence.i`, enables the data cache, and then jumps to the program.
  At start-up, the loader writes back and invalidates the entire data cache, so that data from the previous program is not written back over the new one.

### Programs that run from external memory

The linker script is `sw/sdram.ld`.
It places code, data, and heap in external memory starting at 0x0001_0000, and the stack in the DLM.
The heap ends at 0x01BF_FFFF (0x01C0_0000 and above is left free as the default frame buffer location).
The loader enables the data cache just before it starts a program (`do_run` in `sw/loader.c`).
If `sw/start.S` is built with `START_RETURN_TO_ROM` defined, returning from `main` goes back to the loader in ROM.
For the build steps, see the `hello.bin` target in the Makefile (a 48,368-byte program that uses newlib's printf and fgets).

### Returning to the loader with the reset sequence

When the 8-byte reset sequence `1B 1B 61 65 33 35 30 21` (ESC ESC "ae350!") arrives consecutively on the UART, `rtl/uart_reset_seq.v` asserts AE350's `HW_RSTN` for 10 µs, and AE350 restarts from the loader in ROM.
A hung program can be recovered this way without a power cycle.
The SDRAM controller and the sequence detector itself are not reset.
While the loader is receiving data, detection is disabled (the CTRL register in `rtl/apb_uart.v`), so a program that contains these 8 bytes does not trigger a reset.
Sending input that contains these 8 bytes while a program is running does trigger a reset.

### Loader tests

| Command                | Description                                                                                                                                                                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `make test-loader`     | Rejected commands, GO, timeout, receive errors, CRC-32, data containing the reset sequence, recovery from a program that never returns by the reset sequence, and sending and running hello (sent at the same 1.25 Mbps pace as on the board, so it takes a few minutes) |
| `make test-sdram-load` | Put hello into the SDRAM model with the testbench's `+sdram_load` instead of sending it with the loader, send only `run`, and check the output                                                                                                                           |
| `make test-uart-reset` | Unit test of the reset sequence detector                                                                                                                                                                                                                                 |
| `make test-uart-tool`  | Unit test of tools/ae350_uart.rb (uses a UNIX domain socket pair in place of a serial port)                                                                                                                                                                              |

All the tests in the table are part of `make test`.
The command scripts for `make test-loader` and `make test-sdram-load` are generated by `tools/loader_test.rb` and fed to the testbench through `+uart_script`.

Sending a large program with the loader takes a long time in simulation (each byte waits 640 APB_CLK cycles, as on the board).
The SDRAM testbench (`build/tb_sdram/Vtb_mem`) can instead write a program into the SDRAM model at 0x0001_0000 before the simulation starts.
Pass `+sdram_load=<hex file, one byte per line>` and `+sdram_load_len=<number of bytes>`, and put only `S run 00010000` (after `W READY`) in the `+uart_script` file.
The testbench prints `sdram_load: <bytes> bytes at 0x00010000`; the loader prints only `READY` and `RUN`.

To watch a long simulation while it runs, pass `+progress=<N>`.
The testbench prints `progress: <cycles> / <max_cycles> cycles` every N AHB_CLK cycles (nothing without it).
These lines and the `UART:` lines are flushed as they are printed, so they show up even when the output goes to a file.

### Verified on the board (SDRAM build)

The following two were checked with a 50 MHz DDR_CLK, before the write buffer was added.

- Sent hello in 0.4 s and ran it; after it returned to the loader, sent and ran it again without a power cycle.
- After running a program that never returns, recovered with the reset sequence and ran hello without a power cycle.

Since DDR_CLK was raised to the default 100 MHz, hello and `mem_bench` sent with the loader have run on the board (see "Running on the board").
In the `HDMI=1` build, `fb_demo` and `fb_animate` ran as well (see "HDMI output").

## DDR3 build (DDR_H* connected to the SOM's DDR3)

    MEM=ddr3 ROM=loader sh board/tang_console/build.sh build/board-ddr3

This build connects DDR_H* to the DDR3 on the SOM (two H5TQ4G63EFR chips, 32-bit DQ, 1 GB) instead of the SDRAM on the baseboard.
The DDR3 controller is Gowin's DDR3 Memory Interface IP (400 MHz memory clock, 1:4), and `rtl/ahb_ddr3.v` connects it to DDR_H*.
In simulation, DDR_H* still connects to SDRAM, and the DDR3 build is verified only on the board, because the IP is encrypted and cannot be simulated.

### Generating the IP (first time only)

The IP is generated by Gowin's tools, so it is not included in the repository.
Generate it from the configuration file `board/tang_console/ddr3/ddr3_memory_interface.ipc` with the IP Core Generator in Gowin EDA.

1. Open the IP Core Generator and load `board/tang_console/ddr3/ddr3_memory_interface.ipc` with Open Config File.
2. Check that Device is GW5AST-138 and Device Version is B, then click OK.
3. `ddr3_memory_interface.v` is generated in the same folder.
   "Decode Process failed" may appear, but only the simulation file `.vo` is missing, and synthesis does not use it.

`build.sh` generates the DDR3 PLL (`gowin_pll_mod.v`) into the output directory from `board/tang_console/ddr3/gowin_pll.mod` with Gowin's GowinModgen.

For a board with chip revision C, set `target_device` in the `.ipc` file to `gw5ast138c-007` before generating, and also change `-device_version` in `board/tang_console/ddr3/gowin_pll.mod` to C (for the change to `build.tcl`, see "Running on the board").
This procedure has not been tested on a revision C board.

The configuration file, the PLL wrappers (`gowin_pll.v`, `pll_init.v`), and the pin constraints (`ddr3.cst`) are taken from `ddr_memory/ddr_memory_test_uart` in Sipeed's TangMega-138K-example (Apache-2.0; a DDR3 test that runs on the Tang Console 138K).

### Bridge (`rtl/ahb_ddr3.v`)

- Each DDR_H* transfer (64-bit AHB, DDR_CLK 50 MHz) crosses into the IP clock domain (100 MHz) one at a time and becomes an IP read or write command.
  One IP command reads or writes 32 bytes (32-bit DQ × 8 beats).
- A write updates only the bytes within the 32 bytes selected by HSIZE and the address; the other bytes are masked.
  The bridge responds to AE350 as soon as the IP accepts the command.
- A read fetches 32 bytes, returns the 8 bytes selected by address bits 4 to 3, and keeps the 32 bytes.
  Later reads within the same 32 bytes are served from the kept data without accessing the IP.
  Writes within the same 32 bytes also update the kept data.
- Addresses beyond 1 GB get an error response.
  The exception is the 32 bytes at 0x7F00_0000, which hold performance counters that can be read (`sw/mem_bench.c` takes the difference before and after each measurement).

  | Offset | Contents                                          |
  | ------ | ------------------------------------------------- |
  | +0x00  | Number of read transfers                          |
  | +0x04  | DDR_CLK cycles AE350 was stalled on reads         |
  | +0x08  | Number of write transfers                         |
  | +0x0C  | DDR_CLK cycles AE350 was stalled on writes        |
  | +0x10  | IP clock cycles until a read command is accepted  |
  | +0x14  | IP clock cycles from a read command to its data   |
  | +0x18  | IP clock cycles until a write command is accepted |
  | +0x1C  | Number of reads served from the kept 32 bytes     |

### Access speed

AE350 CPU cycles per access at 800 MHz, measured with `sw/mem_bench.c` with the data cache off.

| Access                    | DDR3         | SDRAM (DDR_CLK 50 MHz, before the write buffer) |
| ------------------------- | ------------ | ----------------------------------------------- |
| Sequential write          | 96 (120 ns)  | 96.5 (121 ns)                                   |
| Sequential read           | 179 (224 ns) | 320 (400 ns)                                    |
| Random read (4 KB stride) | 468 (585 ns) | 320 (400 ns)                                    |

In sequential reads, 7 out of every 8 reads are served from the kept 32 bytes.
The SDRAM column was measured with the same 50 MHz DDR_CLK as the DDR3 build and before the write buffer was added (current SDRAM values are in "SDRAM build bridge").
In random reads, every read goes to the IP, and the IP alone (from the read command to the data) takes about 32 IP clock cycles (320 ns).
The time spent before DDR_H* (inside AE350) and in the clock domain crossing is the same as in the SDRAM build.
With the data cache enabled, CoreMark scores were almost the same for the DDR3 and SDRAM builds (2183.7 and 2183.8).

### Combining with the Hazard3 version

`CPU=hazard3 MEM=ddr3` also builds.
For the Hazard3 version, `build.sh` sets the placement option (Gowin's `place_option`) to 2.
The critical path inside Hazard3 (from receiving an instruction through decode and bypass selection) has almost no slack at 40 MHz; in the DDR3 build, core_clk reached 38.5 MHz with the default placement and 40.1 MHz with `PLACE=2`.

### Verified on the board

- With `sw/ddr3_check.c` (placed in the ILM; writes to DDR3 with the data cache off and reads back), address 0 and addresses 2^5 to 2^29 (the address lines for 1 GB), the four 8-byte words within 32 bytes (one IP command), and byte, halfword, and word writes all matched, and an address beyond 1 GB (0x4000_0000) raised exception 5.
- Ran hello and CoreMark (`build/coremark.bin`) from DDR3.
- Through the loader, the CRC-32 of data sent to 0x3FFF_0000 and 0x0200_0000 matched, and 32 bytes at 0x3FFF_FFF0 and an address of 0x4000_0000 were rejected with `ERR range`.
- The Hazard3 version (`CPU=hazard3 MEM=ddr3`) also ran `ddr3_check`, `mem_bench`, hello, and CoreMark (8.28 from DDR3).

## LiteDRAM build (open-source DDR3 controller)

    MEM=litedram ROM=loader sh board/tang_console/build.sh build/board-litedram

This build uses the same SOM DDR3 as the DDR3 build (two chips, 32-bit DQ, 1 GB), but with LiteDRAM (BSD-2-Clause) as the controller instead of Gowin's IP.
The addresses and size are the same as the DDR3 build, so `sw/ddr3_check.c` and `sw/mem_bench.c` run unchanged.
It is slower than Gowin's IP, but it is open source down to the generated Verilog, and it does not require generating an IP with the IP Core Generator.

### Creating the LiteX virtual environment (first time only)

On every synthesis run, `build.sh` uses LiteDRAM's `litedram_gen` to generate the controller Verilog in the output directory from the configuration file (`board/tang_console/litedram/tang_console.yml`).
Install `litedram_gen` in a Python virtual environment and pass its location with `LITEX_VENV`, for example `MEM=litedram LITEX_VENV=<venv> sh board/tang_console/build.sh`; there is no default.
The tested versions are listed below, and all are installed with pip.

| Package                         | Repository                                                   | Version |
| ------------------------------- | ------------------------------------------------------------ | ------- |
| migen                           | https://github.com/m-labs/migen                              | e19524c |
| litex                           | https://github.com/enjoy-digital/litex                       | 8cba6a6 |
| litedram                        | https://github.com/enjoy-digital/litedram                    | 60b5ae1 |
| litex-boards                    | https://github.com/litex-hub/litex-boards                    | 78bc7d7 |
| pythondata-cpu-vexriscv         | https://github.com/litex-hub/pythondata-cpu-vexriscv         | 642ecfe |
| pythondata-software-picolibc    | https://github.com/litex-hub/pythondata-software-picolibc    | 6a13ccc |
| pythondata-software-compiler_rt | https://github.com/litex-hub/pythondata-software-compiler_rt | 6eb7660 |
| meson                           |                                                              | 1.9.1   |
| ninja                           |                                                              | 1.13.0  |

Install each repository at the commit listed above.
picolibc and compiler_rt keep their sources in git submodules, so install them from git rather than from a tarball.

    python3 -m venv <venv>
    <venv>/bin/pip install meson==1.9.1 ninja==1.13.0
    <venv>/bin/pip install \
        https://github.com/m-labs/migen/archive/e19524c963a8342952840983047557707fbe0b6a.tar.gz \
        https://github.com/enjoy-digital/litex/archive/8cba6a6cc4455e5549b67ef8f9388116e9294d71.tar.gz \
        https://github.com/enjoy-digital/litedram/archive/60b5ae1b1ee5bc16ea695a93399434919797ff31.tar.gz \
        https://github.com/litex-hub/litex-boards/archive/78bc7d7e4a3b88098d552345444f2739f15a04f3.tar.gz \
        https://github.com/litex-hub/pythondata-cpu-vexriscv/archive/642ecfed1c84460555d6d803d660cc60cfc1ecb6.tar.gz \
        git+https://github.com/litex-hub/pythondata-software-picolibc@6a13ccce7c575b32c102dd9dc52178505b81fe39 \
        git+https://github.com/litex-hub/pythondata-software-compiler_rt@6eb76609c9627bf26635e57c63fb22cda7115887

The generated controller includes a small CPU (VexRiscv) that performs initialization and read leveling, together with its firmware (the LiteX BIOS).
The firmware is built with the same RISC-V compiler as the other programs (`riscv64-elf-gcc`).
`build.sh` rewrites the paths the generated Verilog uses to load the ROM contents into absolute paths, and adds the VexRiscv Verilog from the virtual environment to synthesis.
Generated files are not included in the repository.

### Configuration

| Item      | Setting                                                                                                                                             |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Speed     | 1:2, controller at 50 MHz, DDR3 clock at 100 MHz (200 MT/s, DLL off)                                                                                |
| User port | native (32 bytes per access, 25-bit address)                                                                                                        |
| Pins      | `board/tang_console/litedram/ddram.cst` (the first chip from LiteX-Boards' Tang Console definition, the second from the .cst in Sipeed's DDR3 test) |

The faster configuration (1:4, controller at 100 MHz, DDR3 at 400 MHz) is not used because the controller clock did not meet timing at 100 MHz.
The details are at the top of `tang_console.yml`.

From power-on until initialization and leveling complete, LiteDRAM's initialization log (115,200 bps) appears on the board's UART.
After that, the UART switches over to AE350.

### Bridge (`rtl/ahb_litedram.v`)

Like `rtl/ahb_ddr3.v`, this bridge moves DDR_H* transfers into the LiteDRAM controller clock domain (50 MHz) and converts them into native port commands.
It also keeps the last 32 bytes read, returns an error response for addresses beyond 1 GB, and uses the same counter layout at 0x7F00_0000 (the "IP clock" in the counters is the LiteDRAM controller clock).
The DDR3 size and access width are parameters (`MEM_AW`, `LINE_AW`), so a single DDR3 chip (512 MB, 16 bytes) is also supported.

### Access speed

AE350 CPU cycles per access, measured under the same conditions as the DDR3 build (`sw/mem_bench.c`, data cache off, 800 MHz).

| Access                    | LiteDRAM     | DDR3 (Gowin IP) | SDRAM (DDR_CLK 50 MHz, before the write buffer) |
| ------------------------- | ------------ | --------------- | ----------------------------------------------- |
| Sequential write          | 298 (372 ns) | 96 (120 ns)     | 96.5 (121 ns)                                   |
| Sequential read           | 260 (325 ns) | 179 (224 ns)    | 320 (400 ns)                                    |
| Random read (4 KB stride) | 781 (976 ns) | 468 (585 ns)    | 320 (400 ns)                                    |

A read takes about 34 controller clock cycles from command to data, almost the same as Gowin's IP (about 32 cycles).
The controller clock is half that of Gowin's IP (50 MHz versus 100 MHz), so the time is about twice as long.
A write takes about 12 controller clock cycles until the command and data are accepted (1 cycle with Gowin's IP).

### Verified on the board

- LiteDRAM's initialization log reported 1.0 GiB 32-bit @ 200 MT/s, read leveling passed for all 4 DQS groups, and LiteDRAM's built-in memory test passed.
- With `sw/ddr3_check.c`, the 1 GB address lines, the four 8-byte words within 32 bytes, and byte, halfword, and word writes all matched, and an address beyond 1 GB (0x4000_0000) raised exception 5.
- The 1024 words read in the sequential read of `sw/mem_bench.c` matched the values written.
- Ran hello from DDR3 (in a single-chip, 512 MB configuration).

## HDMI output (test pattern and a frame buffer drawn by the CPU)

    HDMI=1 ROM=loader sh board/tang_console/build.sh build/board-hdmi

This build sends a 1280×720 / 60 Hz (CEA-861 VIC 4) test pattern to the board's HDMI connector.
The test pattern is eight color bars, each 160 pixels wide (from the left: white, yellow, cyan, green, magenta, red, blue, black).
HDMI audio packets (48 kHz) are sent as well, but the audio is silent.

In the SDRAM build (no `MEM` setting), it can also show a frame buffer that the CPU draws in SDRAM (see "Using the frame buffer" below).
Until the display is enabled, it shows the color bars.
`HDMI=1` with the DDR3 builds (`MEM=ddr3`, `MEM=litedram`) shows only the color bars.

The output circuit is hdl-util/hdmi (`rtl/vendor/hdmi/`).
With `HDMI=1`, the whole synthesis project is read as SystemVerilog 2017, because hdl-util/hdmi is written in SystemVerilog.

| Part                 | Files                                             | Description                                                                                                                                                   |
| -------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Output circuit       | `rtl/vendor/hdmi/`                                | TMDS encoding, data island packets, and the serializer using `OSER10`. Changes from upstream are listed in `rtl/vendor/hdmi/README.md`                        |
| Test pattern         | `rtl/hdmi_test_pattern.v`                         | Chooses the color bar from the horizontal position                                                                                                            |
| Audio                | `rtl/hdmi_audio_tone.v`                           | The 48 kHz sampling strobe and a square-wave test tone (`top.v` sets the amplitude to 0, so it is silent)                                                     |
| Display circuit      | `rtl/fb_display.v`                                | Frame buffer control registers (APB), a two-line line buffer, and RGB565 to RGB888 conversion. A line that was not loaded in time shows the color bars        |
| Read circuit         | `rtl/fb_sdram_reader.v`, `rtl/sdram_ctrl_hs.v`    | Reads one line (2,560 bytes) from the SDRAM in a row when the display circuit asks. SDRAM arbitration priority: refresh, display reads, CPU reads, CPU writes |
| PLL                  | `board/tang_console/hdmi_pll.v`                   | Makes the 74.25 MHz pixel clock and the 5x clock (371.25 MHz) from 50 MHz                                                                                     |
| Pins and constraints | `board/tang_console/hdmi.cst`, `make_sdc_hdmi.rb` | The four HDMI differential pairs (LVCMOS33D pseudo-differential) and K14 (DVI-A_PSV, see below); timing constraints for the two clocks                        |

In simulation, `make test-hdmi` (included in `make test`) decodes the TMDS values from the output circuit and checks them.
It checks the position and polarity of the sync signals, the video values, the ECC of the data island packets, the number and values of the audio samples, and N and CTS in the audio clock regeneration packets.

`make test-fb-display` connects the display circuit, the SDRAM controller, and the SDRAM model to `hdmi.sv` and runs 13 frames.
It checks that every pixel shows the frame buffer value, that an FB_BASE change takes effect at a frame boundary, and that a line whose load was delayed shows the color bars and sets UNDERRUN.
It also checks that the display follows CTRL and FB_BASE after a reset of the CPU alone or of the pixel clock side alone, and that CTRL and FB_BASE written back to back take effect together.

`make test-fb` has the Hazard3 CPU draw into the frame buffer and enable the display, and checks that the displayed pixels match what was drawn.

### Using the frame buffer

The screen is 1280 × 720, and a pixel is RGB565 (16 bits: red 15-11, green 10-5, blue 4-0).
A row is 2,560 bytes, and the frame buffer is 1,843,200 bytes.
Its default location is 0x01C0_0000 (the 28 MB point of the SDRAM), which does not overlap the heap of programs that run from external memory (up to 0x01BF_FFFF).
The control registers start at APB address 0xF800_2000 (`sw/fb.h`).

| Address     | Name    | Description                                                                                                                        |
| ----------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 0xF800_2000 | CTRL    | bit 0 ENABLE (0 shows the color bars, 1 shows the frame buffer; 0 after reset)                                                     |
| 0xF800_2004 | FB_BASE | Start address of the frame buffer (low 4 bits are 0; an address within the 32 MB SDRAM, bits 31–25 are 0; 0x01C0_0000 after reset) |
| 0xF800_2008 | FRAME   | Number of frames shown (increments at the start of vertical blanking; read only)                                                   |
| 0xF800_200C | STATUS  | bit 0 UNDERRUN (a line was not loaded in time; write 1 to clear)                                                                   |

- CTRL and FB_BASE are taken at the start of a frame.
  Switching FB_BASE to a finished buffer keeps a half-drawn picture off the screen (`sw/fb_animate.c` alternates between two buffers).
- Call `fb_sync()` before switching the display (before writing CTRL or FB_BASE).
  It waits until the writes still in the bridge's write buffer have reached the SDRAM.
- A program started by the loader runs with the data cache enabled.
  Pixels drawn through the cache must be written out with `fb_flush_dcache()` before calling `fb_sync()`.
  With the data cache off (bit 1 of mcache_ctl cleared), writes go straight to the SDRAM.
- While one line is on the screen, the display circuit loads the next line from the SDRAM.
  During each load (about 8 µs per line), CPU reads from the SDRAM wait; CPU writes complete without waiting while the write buffer has room.

Two programs are provided for checking (both run from ILM and are sent with the loader).

    make build/fb_demo.bin build/fb_animate.bin
    ruby tools/ae350_load.rb /dev/cu.usbserial-<N>1 build/fb_demo.bin A0000000
    ruby tools/ae350_load.rb /dev/cu.usbserial-<N>1 build/fb_animate.bin A0000000

`fb_demo` draws a picture over the whole screen twice and prints the time each took.
`fb_animate` keeps moving a 64 × 64 square one step per frame, bouncing it off the screen edges (to stop it, send the next program with the loader).

### Verified on the board

- In the `HDMI=1 ROM=loader` build, the color bars appeared on the monitor and the 1 kHz test tone played (amplitude 2048, before the audio was made silent).
- After the amplitude was set to 0, the color bars still appeared and no sound played.
- In the `HDMI=1 ROM=loader` build (SDRAM build, DDR_CLK 100 MHz), the `fb_demo` picture and the moving square of `fb_animate` appeared on the monitor.
  No line was loaded too late (no UNDERRUN).
  The measured values are below (one frame is 16.7 ms).

  | Measurement                                                                      | Time     |
  | -------------------------------------------------------------------------------- | -------- |
  | Draw the whole screen (data cache off, first pass of `fb_demo`)                  | 25.4 ms  |
  | Draw the whole screen (data cache on, including the write-out, while displaying) | 121.7 ms |
  | Erase and redraw the square and switch buffers (`fb_animate`, every frame)       | 0.16 ms  |

- `HDMI=1` combined with other build options (`ROM=probe`, `CPU=hazard3`, `MEM=ddr3`, and so on) has not been tried on the board.

### Pitfalls

Getting the HDMI output onto a monitor stopped at the following three points.
Each cause was confirmed from messages of the synthesis and place-and-route tools or from values measured on the board.
A fourth setting (DVI-A_PSV), made after reading the schematic, is described at the end.

**PLL VCO and PFD ranges**: the GW5AST-138 PLL needs the VCO within 650–1300 MHz and the PFD (input ÷ IDIV) within 19–81.25 MHz (the values reported by the place-and-route messages PA1019 and PA2078).
A VCO outside the range only produces a warning (PA1019) and the bitstream is still generated; a PFD outside the range is an error (PA2078).
74.25 MHz cannot be made from 50 MHz with integer dividers, so two PLLs are chained, with 67.5 MHz in between.
The setting that goes through 27 MHz (VCO 1350 MHz and 1485 MHz, as in an existing HDMI design for the Tang Console 138K) exceeds the VCO range.
There is no setting that goes through 27 MHz and stays within both ranges without fractional division.

**PLL ICP and LPF**: when the charge pump current (ICP) and the loop filter resistor (LPF) were not supplied from outside, the second PLL (PFD 67.5 MHz, multiplier 11) did not lock.
Measured on the board, the lock signal stayed at 0 and the pixel clock wandered between 61 and 63 MHz.
The HDMI circuit is held in reset until the PLL locks, so the monitor showed "no signal".
With `PLL_INIT` on both PLLs (`board/tang_console/ddr3/pll_init.v`, which tries candidate ICP and LPF values for the multiplier in turn), as in PLLs generated by the Gowin tools, the PLL locked at exactly 74.25 MHz.

**`OSER10` reset**: the `RESET` of `OSER10` is an asynchronous reset.
With a reset synchronized to the pixel clock, its release was checked against the 5x clock (period 2.694 ns) and failed in place and route with a recovery violation (worst -7.258 ns).
A separate serializer reset, `serializer_reset`, was added to `hdmi.sv`, and the inverted PLL lock is connected to it asynchronously.

**499 Ω on the HDMI lines (DVI-A_PSV)**: the eight HDMI lines on the board are AC-coupled through 100 nF capacitors, and on the connector side each goes to GND through a 499 Ω resistor and a transistor (Q11) (page 9 of the schematic Tang_138K_Console_V32001A).
The gate of Q11 is FPGA pin K14 (DVI-A_PSV); when it is not driven, a 100 kΩ resistor on the board turns Q11 off and the 499 Ω resistors are disconnected.
With `HDMI=1`, K14 is driven to 1.
This was not the cause of the missing picture; it avoids leaving the pin in an undefined state.
Whether the picture appears with K14 undriven has not been tried.

Showing the frame buffer stopped at the following three points.

**Data cache enabled by the loader**: The loader enables the data cache just before it starts a program.
`fb_animate`, which drew without changing the cache setting, switched FB_BASE while drawn pixels were still in the cache, so the display circuit read old pixels.
Some frames also took longer to redraw than the time left before the next frame (about 0.64 ms).
The bridge's counters showed more than 1,200 reads from the SDRAM in a write-only drawing step (every write was loading a cache line).
`fb_animate` now writes out the data cache and then turns it off at the start.

**Write buffer and display ordering**: The bridge completes a write as soon as it enters the write buffer.
Because the display circuit reads the SDRAM directly, switching the display right after the CPU finishes drawing can make it read ahead of writes still in the buffer.
A read from the SDRAM range waits until the buffer is empty, and `fb_sync()` uses that.

**DDR_CLK limit**: With DDR_CLK at 133 MHz (800 MHz ÷ 6), place-and-route reported timing violations (worst -0.32 ns).
AE350 sits at the edge of the FPGA, and the path that uses AE350's address-phase signals for the bridge's decision within the same clock cycle does not fit.
At 100 MHz (÷ 8) there were no violations, and the DDR_CLK Fmax was 115-117 MHz.

Changes to hdl-util/hdmi itself (fixing sync signals that came one pixel early, making it readable by Verilator, and others) are listed in `rtl/vendor/hdmi/README.md`.

## License

This repository is licensed under Apache-2.0 (`LICENSE`).
The following files are by other authors and are included under their original licenses.

| Location                                       | Origin                                                                                                                               | License (text)                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `hazard3/`                                     | Hazard3 v1.1.1 (Luke Wren). Changes are listed in [hazard3/README.md](hazard3/README.md)                                             | Apache-2.0 (hazard3/LICENSE)                                    |
| `rtl/vendor/verilog-uart/`                     | verilog-uart (Alex Forencich)                                                                                                        | MIT (rtl/vendor/verilog-uart/COPYING)                           |
| `rtl/vendor/hdmi/`                             | hdmi (hdl-util, Sameer Puri)                                                                                                         | MIT or Apache-2.0 (rtl/vendor/hdmi/LICENSE-MIT, LICENSE-APACHE) |
| `tb/vendor/zeitlos/sdram_model.v`              | zeitlos (Lone Dynamics). Changes are listed at the top of the file                                                                   | Custom terms (tb/vendor/zeitlos/LICENSE.md)                     |
| `board/tang_console/ddr3/`                     | Sipeed's TangMega-138K-example. The origin of each file is in [board/tang_console/ddr3/README.md](board/tang_console/ddr3/README.md) | Apache-2.0 (LICENSE)                                            |
| `board/tang_console/litedram/tang_console.yml` | examples/tang_mega_138k_pro.yml in LiteDRAM                                                                                          | BSD-2-Clause (board/tang_console/litedram/LICENSE.litedram)     |
| `board/tang_console/litedram/ddram.cst`        | First DDR3: LiteX-Boards' Tang Console definition                                                                                    | BSD-2-Clause (board/tang_console/litedram/LICENSE.litex-boards) |
| `board/tang_console/litedram/ddram.cst`        | Second DDR3: Sipeed's TangMega-138K-example                                                                                          | Apache-2.0 (LICENSE)                                            |

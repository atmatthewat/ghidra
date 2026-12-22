# ADSP219x

Analog Devices ADSP-219x 16-bit fixed-point DSP family (ADSP-2191, ADSP-2195, ADSP-2196,
ADSP-2199x), disassembled in the ADI algebraic assembly syntax.

Written from the *ADSP-219x DSP Instruction Set Reference* (rev 2.0) and the
*ADSP-219x/2191 DSP Hardware Reference* (rev 1.1). The compiler specification follows the
run-time model in the *VisualDSP++ 3.5 C/C++ Compiler and Library Manual for ADSP-219x
DSPs* (rev 4.1).

## Memory

The ADSP-219x has one 24-bit address space whose words are 24 or 16 bits wide. The module
splits it by bus into `pm` (24-bit words: instructions and `PM()` data), `dm` (16-bit words:
`DM()` data), `io` (`IO()` peripheral registers) and `sysreg` (`REG()` system control
registers). The same word address in `pm` and `dm` names the same physical location, so an
image is loaded with its 24-bit memory in `pm` and its 16-bit memory in `dm`.

There is no loader for VisualDSP++ executables. A raw image is loaded with the binary
loader, one block per memory space: three bytes per word, most significant byte first, for
`pm`, and two bytes per word, most significant byte first, for `dm`. Memory dumps that store
the three bytes of a 24-bit word in another order have to be converted first. The interrupt
vector table starts at `pm:000000`, one vector every 0x20 words.

A `dm` block that holds RAM needs write permission. The binary loader sets it; a block
created by a script or in the Memory Map without it is read-only, and the decompiler takes
the contents of read-only memory as constants: variables are replaced by the values in the
dump, code that tests them is dropped as unreachable, and switch statements indexed by them
are not recovered.

## Assumptions made for analysis

The processor specification assumes the reset state at every function entry: page
registers 0, circular buffering off (L0-L7 = 0), bit-reversed addressing, ALU saturation,
the AV latch and biased rounding off. The compiler specification adds what compiled C/C++
code relies on: M5 = -1, the multiplier in integer mode and CCODE = 8. Code that sets any of
these is analysed with the values it sets; hand-written code with other conventions may need
the register values set at function entry.

The ASTAT flags and the MSTAT mode bits are registers of their own (`AZ`, `AN`, ...,
`AR_SAT`, `M_MODE`, ...), and so is the rounding mode bit of ICNTL (`BIASRND`). To set one
of them at a function entry, set that register; a value set for ASTAT, MSTAT or ICNTL as a
whole does not reach them.

## Shared function entry and exit routines

Some code built with VisualDSP++ sets up and tears down stack frames in shared routines
instead of in each function. A function then starts with

    SI = <negative frame size>
    CALL <entry routine>

or with a call to a second entry point one instruction earlier that sets `SI = 0`, and ends
with a jump to an exit routine. The entry routine starts with `POP PC`, `AY0 = STACKA`,
`AX0 = STACKP`, `DM(I4 += M5) = I5, I5 = I4`; the exit routine starts with `I6 = I5`,
`MODIFY (I6 += M5)`, `STACKA = DM(I6 += M5)`. Because the frame pointer is set inside the
routine, the decompiler shows the locals of such functions as offsets from an unknown I5.

The compiler specification has three call fixups for this: `visualdsp_frame_enter`,
`visualdsp_frame_enter_0` (the entry point that clears SI) and `visualdsp_frame_exit`. Open
Edit Function on each routine and select its call fixup.

The memory model, the conventions shared by the instruction files, what is not modelled and
the points on which the manuals are unclear are described at the top of
`data/languages/adsp219x_core.sinc`.

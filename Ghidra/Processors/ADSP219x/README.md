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

## Assumptions made for analysis

The processor specification assumes the reset state at every function entry: page
registers 0, circular buffering off (L0-L7 = 0), bit-reversed addressing, ALU saturation and
the AV latch off. The compiler specification adds what compiled C/C++ code relies on: M5 = -1,
the multiplier in integer mode and CCODE = 8. Code that sets any of these is analysed with
the values it sets; hand-written code with other conventions may need the register values
set at function entry.

The memory model, the conventions shared by the instruction files, what is not modelled and
the points on which the manuals are unclear are described at the top of
`data/languages/adsp219x_core.sinc`.

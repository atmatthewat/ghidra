# ADSP219x

Analog Devices ADSP-219x 16-bit fixed-point DSP family (ADSP-2191, ADSP-2195, ADSP-2196,
ADSP-2199x), disassembled in the ADI algebraic assembly syntax.

Written from the *ADSP-219x DSP Instruction Set Reference* (rev 2.0) and the
*ADSP-219x/2191 DSP Hardware Reference* (rev 1.1).

The ADSP-219x has one 24-bit address space whose words are 24 or 16 bits wide. The module
splits it by bus into `pm` (24-bit words: instructions and `PM()` data), `dm` (16-bit words:
`DM()` data), `io` (`IO()` peripheral registers) and `sysreg` (`REG()` system control
registers). The same word address in `pm` and `dm` names the same physical location, so an
image is loaded with its 24-bit memory in `pm` and its 16-bit memory in `dm`.

The memory model, the conventions shared by the instruction files, what is not modelled and
the points on which the manuals are unclear are described at the top of
`data/languages/adsp219x_core.sinc`.

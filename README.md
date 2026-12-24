# Embedded Systems Programming on ARM Cortex-M3/M4

Low-level ARM Cortex-M3/M4 projects for the STM32F407, written in C and
inline assembly with STM32CubeIDE. The projects explore the processor
architecture directly: exception handling, privilege levels, the NVIC,
and system calls.

## Projects (`cortexmx/`)

- `access_levels` - privileged vs unprivileged access
- `bit_banding` - Cortex-M bit-banding
- `exception_entry_exit` - exception entry/exit behavior
- `fault_gen` - generating and handling faults
- `inline_1` - inline assembly basics
- `interrupt_priority` - NVIC interrupt priorities
- `operation_modes` - handler vs thread mode
- `stack` - stack operations and MSP/PSP
- `svc_number` - extracting the SVC number
- `svc_operation` - SVC-based system calls
- `t-bit` - Thumb state T-bit
- `task_scheduler` - simple round-robin task scheduler
- `USART3_int_pend` - USART3 interrupt pending behavior

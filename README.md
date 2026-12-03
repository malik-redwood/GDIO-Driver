# Bare-Metal GPIO on STM32 (NUCLEO-F411RE)

Blinks the NUCLEO-F411RE's onboard LED by programming the STM32F411's registers directly in C.
It uses **no vendor HAL** and no generated drivers: only the register definitions from CMSIS and
the chip's reference manual.

The point of the project is to understand what a call like `HAL_GPIO_TogglePin()` actually does
underneath: which clock has to be switched on, which bits configure a pin, and how a write to
memory becomes a voltage on a pin.

## Hardware

| | |
|---|---|
| Board | ST NUCLEO-F411RE |
| MCU | STM32F411RE, ARM Cortex-M4F, 512 KB flash, 128 KB RAM |
| LED | LD2 (green), on pin **PA5** |
| Clock | Default 16 MHz internal oscillator (HSI), with no clock configuration |

## How it works

On an STM32, peripherals are controlled by **memory-mapped registers**: writing to particular
addresses turns hardware on and off. Blinking the LED takes three steps.

**1. Turn on the GPIOA clock.** Peripherals start unpowered to save energy. GPIOA sits on the
AHB1 bus, so its clock is switched on by bit 0 of `RCC_AHB1ENR` (address `0x40023830`).

```c
#define GPIOA_EN (1 << 0)
RCC->AHB1ENR |= GPIOA_EN;
```

**2. Make PA5 an output.** Each pin has two mode bits in `GPIOA_MODER`, so pin 5 uses bits
11:10. `01` means general-purpose output. Bit 11 is already `0` after reset, so only bit 10
needs to be set.

```c
#define MODER_5_OUT (1 << 10)
GPIOA->MODER |= MODER_5_OUT;
```

**3. Toggle the pin.** Bit 5 of the output data register `GPIOA_ODR` drives PA5 high or low.
XOR flips it, and an empty counting loop provides the delay between flips.

```c
while (1) {
    for (volatile int i = 0; i < 900000; i++) {}
    GPIOA->ODR ^= (1 << 5);
}
```

`|=` is used rather than `=` so that only the target bit changes and every other bit in the
register keeps its value.

### Why the delay counter is `volatile`

The loop body is empty, so an optimizing compiler is allowed to delete it. Compiled at `-O2`
without `volatile`, the loop disappears completely and the LED toggles millions of times a
second. It then looks dimly lit instead of blinking. `volatile` forces every iteration to
actually happen. (STM32CubeIDE's default Debug build doesn't optimize, which is why the
problem stays hidden there.)

## Build and flash

Requirements: [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) and a
NUCLEO-F411RE connected by USB. The board's built-in ST-LINK is the programmer.

1. Clone this repository.
2. In STM32CubeIDE, choose **File → Import → General → Existing Projects into Workspace** and
   select the cloned folder.
3. Build with **Project → Build Project** (hammer icon).
4. Flash and run with **Run → Run As → STM32 C/C++ Application**, and accept the default
   debug configuration.

LD2 starts blinking.

## Project structure

```
Gpio_BareMetal/
├── Src/
│   ├── main.c                       # the program: clock enable, pin setup, blink loop
│   ├── syscalls.c                   # newlib system-call stubs (generated)
│   └── sysmem.c                     # heap support for malloc (generated)
├── Startup/
│   └── startup_stm32f411retx.s      # vector table and reset handler: sets up RAM, calls main()
├── Drivers/CMSIS/                   # ARM core and ST device register definitions only
├── STM32F411RETX_FLASH.ld           # linker script: places code in flash
├── STM32F411RETX_RAM.ld             # linker script: alternative that runs from RAM
└── .project, .cproject              # STM32CubeIDE project files
```

Only `main.c` is hand-written. `Drivers/CMSIS` holds just the headers this chip needs
(`stm32f4xx.h`, `stm32f411xe.h` and the Cortex-M4 core headers), not ST's whole STM32F4 family.

## What I learned

- How the reset handler in the startup file prepares memory and calls `main()`
- Clock gating: why every peripheral must be enabled in RCC before it responds
- Reading the reference manual's register maps and turning bit fields into masks
- Why `volatile` matters for both delay loops and hardware registers

## Next steps

- [ ] A reusable driver API (`gpio_init`, `gpio_write`, `gpio_read`, `gpio_toggle`) that works
      for any port and pin
- [ ] Atomic pin writes with the `BSRR` register instead of read-modify-write on `ODR`
- [ ] Read the blue user button (PC13) with an EXTI interrupt and debouncing
- [ ] Replace the busy-wait with SysTick for accurate, CPU-friendly timing

## References

- STMicroelectronics **RM0383**: STM32F411xC/E reference manual. See the *Reset and clock
  control (RCC)* and *General-purpose I/Os (GPIO)* chapters.
- STMicroelectronics **UM1724**: STM32 Nucleo-64 boards user manual (LD2 on PA5).
- CMSIS headers © ARM Limited and STMicroelectronics, under their included licenses.

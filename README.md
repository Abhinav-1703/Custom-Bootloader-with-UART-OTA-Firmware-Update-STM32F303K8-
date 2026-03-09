# Custom-Bootloader-with-UART-OTA-Firmware-Update-STM32F303K8-
• Designed a 16KB primary bootloader at 0x08000000 on an STM32F303K8 (64KB flash); authored a custom linker script to partition flash into bootloader (16KB), application (46KB), and metadata (2KB) regions.
• Implemented UART-based OTA firmware update using XMODEM over USART2 (ST-Link virtual COM), with flash page erase/program routines to write the received binary into the application region.
• Added CRC-32 firmware integrity verification and metadata storage (length + CRC) with fallback protection, and implemented vector table relocation (SCB->VTOR) with safe application jump to Reset_Handler; validated end-to-end using ST-Link SWD and serial terminal.

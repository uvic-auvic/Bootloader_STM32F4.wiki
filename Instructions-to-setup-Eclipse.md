# Instructions to setup Eclipse

This guide explains how to setup a project using System Workbench for both the bootloader code and the app code. Some configurations are common and some are different for the two.

## Common Configuration
1. Determine a starting address for the app sector. For now, 0x08008000 is used as the app start address. This is should sufficient unless the bootloader program gets too big. Bootloader start address should be the flash start address. This is 0x08000000 for our STM MCUs.

2. Start a new C project and follow normal procedure for creating a new project. Once complete, verify that the blank project builds without errors.

3. Right click on the project in **Project Explorer**, then click **Properties**. Browse to **C/C++ Build -> Settings** section and the **Tool Settings** tab. Click **MCU GCC Linker -> Miscellaneous**. Under other options, add the linker argument "**-nmagic**". This ensures that only the sectors that the code uses is erased instead of the entire flash.



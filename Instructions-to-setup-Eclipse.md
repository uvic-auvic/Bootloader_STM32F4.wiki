# Instructions to setup Eclipse

This guide explains how to setup a project using System Workbench for both the bootloader code and the app code. Some configurations are common and some are different for the two. In this guide, bootloader refers to the section of code that is responsible for programming the flash. App refers to the actual program that is to be run during normal operation. Sample app project can be found [here](https://github.com/uvic-auvic/Bootloader_STM32F4/tree/master/Sample%20Application%20Project).

## Common Configuration
1. Determine a starting address for the app sector. For now, 0x08008000 is used as the app start address. This is should sufficient unless the bootloader program gets too big. Bootloader start address should be the flash start address. This is 0x08000000 for our STM MCUs.

2. Start a new C project and follow normal procedure for creating a new project. Once complete, verify that the blank project builds without errors.

3. Right click on the project in **Project Explorer**, then click **Properties**. Browse to **C/C++ Build -> Settings** section and the **Tool Settings** tab. Click **MCU GCC Linker -> Miscellaneous**. Under other options, add the linker argument "**--nmagic**". This ensures that only the sectors that the code uses is erased instead of the entire flash.

[[images/Linker Arguments Annotated.PNG]]

## Bootloader Specific Configuration

1. The **LinkerScript.ld** file needs to be changed to reflect the size of the bootloader sector. In this configuration, the bootloader uses the first 2 sectors which occupy memory locations **0x08000000** to **0x08007FFF**. By default, the bootloader sector(ROM) start address should be **0x08000000**. Change the size to **0x8000**.

[[images/Bootloader Linker Script.PNG]]

## App Specific Configuration
1. The **LinkerScript.ld** file needs to be changed to reflect the size and start address of the app sector. The app occupies all sectors after the bootloader (sector 2 and greater). Change the app(ROM) start address to **0x08008000** and the size to **0x78000**.

[[images/App Linker Script.PNG]]

2. The **system_stm32f4xx.c** file needs to be changed to adjust the vector table offset. Find the define **VECT_TAB_OFFSET** in the file. Changes this to the offset of the app start address from the flash start address which is **0x00008000**.

[[images/App vector table offset annotated.png]]
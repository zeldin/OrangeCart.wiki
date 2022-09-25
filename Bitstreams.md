# Orange Cartridge bitstreams

## super-reu

The [super-reu](https://github.com/zeldin/super-reu) is a 1700/1750 compatible memory expansion.
It implements the following improvements over the standard REU:

 * Full 16 mibioctet storage capacity (256 banks)
 * Paced DMA transfers (supporting e.g. sampled sound playback)
 * Up to 16 DMA channels (4 enabled in default builds)
 * MMC64 compatible (albeit at a non-standard register base) SD-card interface, with offload
   functionality for autonomous load into the expansion memory
 * Example movie player application in ROML

Latest release is [v1.1](https://github.com/zeldin/super-reu/releases/tag/v1.1)

## RVCop64

The [RVCop64](https://github.com/zeldin/RVCop64) is a 32-bit RISC-V co-processor.  The RISC-V
processor runs in parallel to the 6510, allowing workloads to be divided between them.
16 mibioctets of fast local memory is available to the RISC-V processor, to avoid contention of
the C64 bus.
Features include
 * LiteX based modular and expandable design
 * BIOS ROM capable of loading software from SD-card or serial port
 * Optional USB support (host or device)

Latest release is [v1.0](https://github.com/zeldin/RVCop64/releases/tag/v1.0)

## foboot

[foboot](https://github.com/zeldin/foboot) is the bootloader for the Orange Cartridge.
It is stored at the beginning of the flash ROM, and is automatically loaded when the
cartridge is powered on.  If the pushbutton on the cartridge is pressed down at that
time, a DFU USB interface is presented to allow programming of the user area of the
flash.  If the button is not pressed, the bitstream in the user area is loaded and
started instead.

In order to prevent accidental bricking, the bootloader can only be reprogrammed
using the JTAG interface.

Latest release is [v4.1](https://github.com/zeldin/foboot/releases/tag/v4.1)
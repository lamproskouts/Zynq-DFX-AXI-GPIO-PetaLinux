# Dynamic Function eXchange (DFX) & Memory-Mapped AXI GPIO on Zynq-7000 (ZedBoard)

Hardware/Software co-design implementing **Dynamic Partial Reconfiguration (DFX)** on an AMD/Xilinx **Zynq-7000 SoC (ZedBoard)** running **Embedded Linux (PetaLinux)**. The system dynamically swaps Reconfigurable Modules (RMs) inside a Reconfigurable Partition (`rp1`) at runtime via Linux FPGA Manager (`fpgautil`) and Device Tree Overlays, while interacting with memory-mapped `AXI GPIO` peripherals and hardware constants (`xlconstant`) from user space using `devmem`.

## System Architecture

* **Static Region (`static_region`)**: Houses the Zynq-7000 Processing System (`processing_system7`), Clocking Wizard, Processor System Reset, AXI SmartConnect, and `DFX Decoupler` to safely isolate AXI transactions during partial reconfiguration.
* **Reconfigurable Partition (`rp1`)**: Exposes a standardized `S_AXI` slave interface, clock/reset lines, and an 8-bit external port (`leds_8bits`) mapped to the ZedBoard onboard LEDs.
* **Reconfigurable Modules (`rp1rm1`, `rp1rm2`, `rp1rm3`)**:
  * `rp1rm1`: Baseline reconfigurable module configuration.
  * `rp1rm2`: Dual `AXI GPIO` configuration (`axi_gpio_0` reading a 32-bit hardware `xlconstant` ID/value and `axi_gpio_1` driving `leds_8bits`).
  * `rp1rm3`: Direct single `AXI GPIO` (`axi_gpio_0`) memory-mapped LED controller.

## Repository Structure

* **`vivado_tcl/`**: Reproducible Vivado Block Design Tcl scripts (`design_1_top.tcl`, `rp1rm1.tcl`, `rp1rm2.tcl`, `rp1rm3.tcl`).
* **`constraints/`**: Physical pinout constraints (`.xdc`) mapping `leds_8bits[7:0]` to ZedBoard LEDs.
* **`images/`**: Block design architecture diagrams for the static/dynamic hierarchy and reconfigurable modules.

## Runtime Verification on PetaLinux

1. **Load Partial Bitstream & Device Tree Overlay**:
   ```bash
   fpgautil -b <partial_bitstream>.bit.bin -o <overlay>.dtbo -f Partial
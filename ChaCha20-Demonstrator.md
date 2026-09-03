This demo shows the creation of a C++ compiler with support for custom (RISCV) instructions to introduce an extension for enabling the ChaCha20 steam cipher on edge devices.

## Getting Started

1. Install Virtual Box
2. Download the Virtual Machine Appliance (see below)
3. Import the Appliance and Launch the Demo
    1. Open Virtual Box, import the appliance and start it
    2. Login using username=`demo` and password=`demo2025`
    3. Run the file "Seal ChaCha20 Demo" on the desktop
4. Follow the instructions from the Jupyter Notebook that gets opened inside the browser
    - When first building the compiler, the browser might run out of memory and the Jupyter tab might crash. If that happens, just wait until the build completes and hit F5 in the browser tab to restore the Jupyter Notebook. You can then continue with the next steps. You can monitor the build progress even if the browser crashed by looking at the file "/home/demo/seal-demo/seal5-demo/.seal5/logs/seal5.log"
    - When launching the instruction set simulator (ETISS), you can open Visual Studio Code from the start menu (inside the VM) and choose `Run -> Start Debugging` (F5). The program may halt at various signals, just continue running (F5) until an interesting breakpoint is reached and `Step Into` the interesting functions and look and the disassembly (right click -> view dissasembly).

## Resources

* RISC-V Summit 2025 Poster: https://riscv-europe.org/summit/2025/media/proceedings/2025-05-15-RISC-V-Summit-Europe-P3.1.04-SCHLAMELCHER-poster.pdf
* RISC-V Summit 2025 Extended Abstract: https://riscv-europe.org/summit/2025/media/proceedings/2025-05-15-RISC-V-Summit-Europe-P3.1.04-SCHLAMELCHER-abstract.pdf
* Virtual Machine (VM) Image: **We are currently looking for a place to upload the ~12 GiB virtual appliance, please check this page for updates (hopefully soon)**
* Jupyter Notebook: [`chacha-demo.ipynb`](https://github.com/tum-ei-eda/seal5/blob/main/ipynb/chacha20_demo/chacha-demo.ipynb)
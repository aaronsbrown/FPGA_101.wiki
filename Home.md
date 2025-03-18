# FPGA Development Environment

This page provides an overview of the tools and software required for FPGA development, including installation methods, dependencies, and common issues.

## Development Tools

| **Category**       | **Tool/Software**               | **Version**                           | **Installation Method**                              | **Configuration Files/Settings**    | **Hardware Dependencies** | **Common Issues & Fixes**                         | **Dependencies Between Tools** | **Notes** |
|-------------------|--------------------------------|--------------------------------------|----------------------------------------------------|-------------------------------------|---------------------------|-------------------------------------------------|--------------------------------|---------|
| **FPGA Tools**    | GTKWave                        | 3.4.0                                | Included with Icarus Verilog                      | N/A                                 | N/A                       | N/A                                             | Used for waveform visualization | For debugging Verilog simulations |
| **FPGA Tools**    | Icarus Verilog                 | v12                                  | Homebrew (/opt/homebrew/bin/iverilog)             | ~/.bashrc or ~/.zshrc (PATH modifications) | N/A | N/A | Used for Verilog simulation | Comes with vvp and GTKWave |
| **FPGA Tools**    | Yosys                          | 0.5                                  | Manual install                                    | ~/.bashrc or ~/.zshrc (PATH modifications) | Alchitry Cu | Installation via Homebrew no longer available | Used for synthesis | User has a Bash script for automation |
| **FPGA Tools**    | iceprog                        | Commit 7fbf8c0 (Feb 7, 2025)         | Installed from icestorm source (manual build)     | ~/.bashrc or ~/.zshrc (PATH modifications) | Alchitry Cu | N/A | Used for bitstream upload | Part of user's Bash automation script |
| **FPGA Tools**    | nextpnr                        | nextpnr-0.7-183                      | Manual install                                    | ~/.bashrc or ~/.zshrc (PATH modifications) | Alchitry Cu | Requires a separate build tree for compilation | Used for placement & routing | User wants to visualize FPGA placement & routing |
| **FPGA Tools**    | vvp                            | v12                                  | Included with Icarus Verilog                      | N/A                                 | N/A                       | N/A                                             | Execution engine for Icarus Verilog | Used to run compiled Verilog code |
| **IDE**          | VSCode                         | 1.98.2 (Universal)                   | Manual install (VSCode website)                   | ~/.vscode/settings.json             | N/A | N/A | N/A | Electron 34.2.0, Chromium 132.0.6834.196, Node.js 20.18.2, V8 13.2.152.36-electron.0, OS: Darwin arm64 24.3.0 |
| **OS**           | macOS                          | 15.3.1                               | Pre-installed                                    | N/A                                 | N/A                       | N/A                                             | N/A | MacBook Pro |
| **VSCode Extension** | TBD                           | TBD                                  | VSCode Marketplace                              | settings.json                        | N/A                       | N/A                                             | N/A | Extensions for Verilog, Bash, etc. |
| **VSCode Extension** | Verilog-HDL/SystemVerilog    | TBD                                  | VSCode Marketplace                              | settings.json                        | N/A                       | N/A                                             | Provides syntax highlighting, linting, and autocomplete for Verilog/SystemVerilog | Installed from Marketplace: mshr-h.VerilogHDL |

## Additional Notes

- Ensure that all FPGA tools are added to your `PATH` variable for seamless execution.
- Simulation tools like Icarus Verilog and GTKWave allow debugging Verilog designs before deploying them to hardware.
- The setup includes a combination of pre-installed system tools, manually installed FPGA toolchains, and IDE integrations to support development.

For more detailed installation instructions, refer to the respective tool documentation or the [Setup Guide](../docs/setup.md).

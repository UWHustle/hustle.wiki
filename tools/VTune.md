### Introduction
VTune is an Intel provided profiler able to utilize Intel PMU events.

### Installation

These steps cover setting up VTune through the interactive installer, 
and not the silent install method. Note that VTune, the dependencies, and 
results files take up considerable amounts of space. If using a 
cloudlab machine, consider requesting additional drive space.

1. Register an account and download the VTune binaries. 
   - There are versions that are bundled with other software, but you
   only need the profiler itself.
   - Download two seperate versions: One for your workstation, one for 
   the machine being profiled.
   - [Download link](https://software.intel.com/en-us/vtune/choose-download#standalone).
2. Install VTune through the GUI on the work station for results
parsing.
3. Copy and extract VTune archive to target machine.
4. Install VTune dependencies.
   - If using a linux machine, the following commands should help.
   - sudo apt-get update
   - sudo apt-get install libgtk-3-0 libasound2 libxss1 libnss3
   - sudo apt-get install xorg openbox
5. Go to the VTune install directory and run "sudo install.sh".
The "install.sh" script will guide you through an install, default 
options should be fine for most experimental setups. The install script 
has to be run from root to properly set up the kernel drivers.
   - Additional info can be found [here](https://software.intel.com/en-us/vtune-install-guide-linux-auto-install).
6. Source VTune.
   - If you installed to the default directory of "/opt/intel/", use
   "source /opt/intel/vtune_profiler/env/vars.sh"
7. VTune can now be run, but will likely throw errors depending on
the type of profiling being performed. The following commands may 
help. These settings can also be set on boot.
   - sudo sh -c "echo 0 > /proc/sys/kernel/yama/ptrace_scope"
   - sudo sh -c "echo 0 > /proc/sys/kernel/kptr_restrict"
   - sudo sh -c "echo 0 > /proc/sys/kernel/perf_event_paranoid"
8. Run VTune. 
   - [General command syntax.](https://software.intel.com/en-us/vtune-help-command-syntax)
   - [Collect syntax.](https://software.intel.com/en-us/vtune-help-collect)
   - [Setting the result dir.](https://software.intel.com/en-us/vtune-help-specifying-the-result-directory-from-the-command-line)
   - As an example: "vtune -collect uarch-exploration -result-dir=/tmp/python_sample 
-- python3 sample.py" would generate the microarchitecture profile for "sample.py".
9. Once the run is finished, VTune will print information regarding the execution
in addition to saving all data to the results folder.
10. Download results and open with the local VTune install to view profile results.
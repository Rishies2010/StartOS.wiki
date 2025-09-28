## The Following Items Must Be Checked To Run _StartOS_ :

  - A 64bit System
  - A Linux Environment
     - Can be Native Linux, A Linux VM, WSL or Cygwin.
  - A Smart Mind

> Steps to prepare your system : 

1) Install Required Packages.
  - Ubuntu : ```sudo apt install xorriso clang make nasm git build-essential qemu-system```
  - Fedora : ```sudo dnf install xorriso clang make nasm git qemu build-essential```
2) Go to a suitable folder and clone.
  - ```git clone https://github.com/Rishies2010/StartOS.git```
3) Change Directory into the cloned repo and make.
  - ```cd StartOS```
  - ```make```
4) Run it.
  - ```make qemu```
      - To run in VBox, make a VM named StartOS, attach the .iso and VHD, get serial output and run `make run`, after which if VM doesnt pass the limine stage, run `make out`.

**Thanks for trying _StartOS_ !**
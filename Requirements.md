## The Following Items Must Be Checked To Run _StartOS_ :

  - A 64bit System
  - A Linux Environment
     - Can be Native Linux, A Linux VM, WSL or Cygwin.
  - A Smart Mind

> Steps to prepare your system : 

1) _Install Required Packages._
  - Ubuntu : ```sudo apt install xorriso clang make nasm git build-essential qemu-system```
  - Fedora : ```sudo dnf install xorriso clang make nasm git qemu build-essential```
2) _Go to a suitable folder and clone._
  - ```git clone https://github.com/Rishies2010/StartOS.git```
3) _Change Directory into the cloned repo and make._
  - ```cd StartOS```
  - ```make```
4) _Run it._
  - ```make qemu```
      - To run in VBox, make a VM named StartOS, attach the .iso and VHD, get serial output and run `make run`, after which if VM doesnt pass the limine stage, run `make out`.

**Thanks for trying _StartOS_ !**
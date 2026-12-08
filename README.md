# **Adaptive Bitrate for Video Streaming on RTP/QUIC Datagrams (ABRoQ)**
## **About**
- This is the main project repository for the **(ABRoQ)** video streaming pipeline. The project uses the [Go Programming Language](https://go.dev/), utilizing the robust Go-based implementation of [RTP over QUIC](https://github.com/mengelbart/roq) by Mathis Engelbart, the primary contributor to the research on RTP over QUIC. 
## **Dependencies**
### **Operating System**
- The project was developed and built on [Ubuntu 26.04 (Resolute Raccoon)](https://ubuntu.com/download/desktop) Linux distribution.
### **Deployment**
- The project has two (2) deployment environments:
    - Virtualization using [VMware Workstation Pro 17](https://www.vmware.com/info/workstation-pro/evaluation) Virtual Machines (VMs).
    - Bare-metal boot using [Live Bootable USB](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows#1-overview) and [Full Bare-metal installation](https://ubuntu.com/download/desktop). Please follow the appropriate installation guides.
### **Development and Setup**
* Make sure that you have installed the necessary packages required by the project. (Refer to the `setup.sh` bash script within the project repository). Furthermore, you may run the `setup.sh` script to install all required dependencies, without doing so manually. Run `sudo ./setup.sh`.
### **Permissions**
- Make sure all bash scripts, and executable files in the project have the necessary read/write permissions on your machine (you have to manually do this as the owner/administrator of your device), and that you have the necessary permissions to execute such commands (e.g., `sudo`):
    - Use this command: `chmod +x <file>`.
### **Other Notes**
- The streaming pipeline only streams `.mp4` video file formats, encoded using the `H.264` video codec.
## **How to Run**
0) Make sure you have cloned/forked this repository to your local repository, or downloaded the files into your device. Open the project directory in the terminal.
1) Run `sudo ./setup.sh` to install all necessary dependencies.
2) Run `sudo ./run_experiment <optimal/middle/suboptimal/packet_loss> <path to video file>` (see scenario profiles below for reference).

### **Scenario Profiles**
| Scenario | Description |
| -------- | -------- |
| Optimal | Static 100 Mbps link. |
| Middle | Oscillating link. (Oscillates between 12 Mbps and 6 Mbps every 3 seconds). |
| Suboptimal | Bottleneck link. Maintains link bandwidth of 12 Mbps for a short duration, and then drops down to 3 Mbps. |
| Packet Loss | Static 100 Mbps link with a 5% random packet loss rate. |

# Using onboard Intel graphics card for display and NVIDIA+CUDA for computing.

For those who wish to setup their PC to use CUDA only for computing, use the following step-by-step tutorial by [Ruohui Wang](https://gist.github.com/wangruohui):

* [Intel for display, NVIDIA for computing](https://gist.github.com/wangruohui/bc7b9f424e3d5deb0c0b8bba990b1bc5)

This might save some resources by not running any Xorg processes on the GPU. Not that even if the onboard graphics card is used for display, Xorg will probe and create a process on the NVIDIA graphics unless told otherwise.

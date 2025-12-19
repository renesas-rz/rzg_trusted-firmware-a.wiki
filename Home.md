# Branch Information
Please refer to the following information about the purpose is for each branch of this repository.

**Trusted Firmware Version**
* The branch name describes the version of Trusted Firmware.

**Software Update Policy:**
* When a new BSP is released, support is changed to that new branch. At that time, the old BSP branch is no longer updated. Any bug fixes or improvements are only pushed to the latest active branch.
* There might be more than one active branch because no all SoC device are on the same branch.
* Please make effort to switch to the latest branch to avoid known issue. By using 'git rebase', you should be able to easily migrate your local comit changes to the latest branch.

**Status Values:**
* **Active**: This branch is supported and might receive updates between releases.
* **EOL**: No future updates to this branch.
* **Preparing**: This branch is still in development and not tested yet.

| Branch | Status | MPU | Description |
| --- | --- | ---| --- |
| [2.10.5/rzg3l_1.0.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.10.5/rzg3l_1.0.0) (tag) | Active | RZ/G3L | G3L BSP 1.0.0 (6.1 kernel) <br> There is no branch, only a tag|
| RZ/G2L: [2.10.5/rz_1.1.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/releases/tag/2.10.5%2Frz_1.1.0) (tag)<br>RZ/G3S: [2.10.5/rz_1.1.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/releases/tag/2.10.5%2Frz_1.1.0) (tag)<br>RZ/G3E: [2.10.5/rzg3e_1.2.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/releases/tag/2.10.5/rzg3e_1.2.0) (tag)<br>RZ/V2H: [2.10.5/rzv2h_1.1.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/releases/tag/2.10.5/rzv2h_1.1.0) (tag) | Active | RZ/G2L, G2LC, G2UL, G3S, G3E<br>RZ/V2H | VLP 4.0.1 (6.1 kernel) <br> There is no branch, only a tags
| [2.10.5/rzv2h_1.1.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.10.5/rzv2h_1.1.0)<br>(tag) | Active | RZ/V2H | BSP 2.0.0 (6.1 kernel) <br> There is no branch, only a tag|
| [2.10.5/rzg3e_1.2.0](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.10.5/rzg3e_1.2.0)<br>(tag) | Active | RZ/G3E | BSP 1.0.0 (6.1 kernel) <br> There is no branch, only a tag|
| [v2.9/rz](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.9/rz) | Active | RZ/G2H, /G2M, /G2N, /G2E, <br>RZ/G2L, /G2LC, /G2UL<br>RZ/V2L | VLP v3.0.5 - v3.0.7 (5.10 kernel) |
| [2.7.0/g3s_1.0.2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.7.0/g3s_1.0.2)<br>(tag) | Active | RZ/G3S | VLP v3.0.7 (5.10 kernel) <br> There is no branch, only a tag|
| [2.7.0/g3s_1.0.0_rc4](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.7.0/g3s_1.0.0_rc4)<br>(tag) | EOL | RZ/G3S | VLP v3.0.6 (5.10 kernel) <br> There is no branch, only a tag|
| [2.7.0/v2h_1.0.4](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.7.0/v2h_1.0.4)<br>(tag) | Active | RZ/V2H | RZ/V2H AI SDK v5.20 (5.10 kernel) <br> There is no branch, only a tag|
| [2.7.0/v2h_1.0.3_rc1](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/2.7.0/v2h_1.0.3_rc1)<br>(tag) | EOL | RZ/V2H | RZ/V2H AI SDK v4.00 (5.10 kernel) <br> There is no branch, only a tag|
| [v2.9/rzg2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.9/rzg2) | Active | RZ/G2H, /G2M, /G2N, /G2E |  VLP64 v1.0.17-RT (4.19 kernel) 
| [v2.8/rzg2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.8/rzg2) | EOL | RZ/G2H, /G2M, /G2N, /G2E |  VLP64 v1.0.15-RT and 1.0.16 (4.19 kernel) |
| [v2.7/rz](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.7/rz) | EOL | RZ/G2H, /G2M, /G2N, /G2E, <br>RZ/G2L, /G2LC, /G2UL<br>RZ/V2L | VLP v3.0.1 - v3.0.4 (5.10 kernel) |
| [v2.7/rzg2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.7/rzg2) | EOL | RZ/G2H, /G2M, /G2N, /G2E |  VLP64 v1.0.13-RT and 1.0.14 (4.19 kernel) |
| [v2.6/rz](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.6/rz) | EOL | RZ/G2H, /G2M, /G2N, /G2E, <br>RZ/G2L, /G2LC, /G2UL | VLP/G v3.0.0 (5.10 kernel) |
| [v2.6/rzg2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.6/rzg2) | EOL | RZ/G2H, /G2M, /G2N, /G2E | VLP64 v1.0.11 - v1.0.12 (4.19 kernel) |
| [v2.5/rzg2l](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.5/rzg2l) | EOL | RZ/G2L, RZ/V2L | Was used for RZ/V2L BSP v1.0.x. Was used for RZ/G2L BSP v1.4 |
| [v2.5/rzg2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.5/rzg2) | EOL | RZ/G2H, /G2M, /G2N, /G2E | VLP64 v1.0.9 - v1.0.10 |
| [v2.4/rzg2](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.4/rzg2) | EOL | RZ/G2H, /G2M, /G2N, /G2E | VLP64 v1.0.7 - v1.0.8 |
| [v2.3/rzg2l](https://github.com/renesas-rz/rzg_trusted-firmware-a/tree/v2.3/rzg2l) | EOL | RZ/G2L | Was used for RZ/G2L BSP v1.0-v1.3 |
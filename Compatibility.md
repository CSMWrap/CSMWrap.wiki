# CSMWrap Compatibility List

This page aims to be a community-driven list of hardware, software, and firmware **that have issues** with CSMWrap.  

**Please [[Contributing]] by opening an issue or pull request with your findings.**

## How to Contribute

When reporting compatibility, please try to include:

*   **CSMWrap Version:** (e.g., Git commit hash or release version)
*   **System Type:** (Desktop, Laptop, Tablet, VM)
*   **Motherboard/System Manufacturer & Model:**  
*   **CPU:** (Your CPU)
*   **GPU:** (Crucial for VBIOS/display issues)  
*   **UEFI Firmware Version:**  
*   **Key UEFI Settings:**  
    *   Secure Boot (Status)  
    *   Above 4G Decoding / Resizable BAR (Status)  
    *   Native CSM (Status)  
*   **Legacy Operating System Tested:** (e.g., FreeDOS 1.3, Windows XP SP3 32-bit, etc.)  
*   **Result:**  
    *   **Works with Issues:** Boots/installs, but has specific problems (e.g., minor display glitches, USB boot fails, etc.). Describe issues.  
    *   **Partially Works:** Boots to a certain point but fails to complete OS installation or full boot. Describe where it fails.  
    *   **Does Not Work:** Fails to boot CSMWrap, or legacy OS boot fails immediately. Describe symptoms.  
*   **Notes:** Any additional observations, workarounds used, or specific configurations.

---

## Reported Compatibility with Issues

### Real Hardware – Desktops / Laptops / Tablets

| CSMWrap Version        | System / Model                            | CPU                    | GPU                             | UEFI Firmware Ver. | Legacy OS             | Result              | Notes                                                                                                                | Reported By |
|------------------------|-------------------------------------------|------------------------|---------------------------------|--------------------|-----------------------|---------------------|----------------------------------------------------------------------------------------------------------------------|-------------|
| `v1.2.1`               | MacBook Pro 13" mid-2010                  | Intel Core 2 Duo P8600 | NVidia GeForce 320M 256MB       | 68.0.0.0.0         |
| `v2.0.0` | Lenovo IdeaPad Slim 3 15ABR8 | AMD Ryzen 5 5625U | AMD Radeon Vega 7 APU | LENOVO KYCN40WW, 02/09/2025(Phoenix Utility) | FreeDOS/ MS-DOS / Win XP / Win 7 | Work without any problem | It works with its respective drivers in Windows (ACPI patch, NVMe driver, etc.). MS-DOS works without any modified drivers, but SBEMU does not start due to the APIC table. | miguel_spanish [#119](https://github.com/FlyGoat/CSMWrap/issues/119) |
 ReactOS               | Does Not Work       | Unsupported chipset, needed Ventoy to be detected | cafehaine [#59](https://github.com/FlyGoat/CSMWrap/issues/59)
| `v1.2.1`               | Intel Atom Z3735F (Bay Trail) device      | Intel Atom Z3735F      | Intel HD (Bay Trail)            | (ia32 UEFI)        | FreeDOS 1.3           | Does Not Work       | Hangs at “Loading FreeDOS 123”; likely Bay Trail VBIOS region not unlocked.                                          | volkertb [#39](https://github.com/FlyGoat/CSMWrap/issues/39) |
| `v1.2.1`               | Asus B85M-E                               | Intel Haswell CPU 4Gen | Integrated iGPU & PCIe AMD6450  | -                  | Win XP SP2 32-bit     | Does Not Work       | XP SP2 fails to initialize on Intel iGPU; black screen or immediate crash. SATA IDE mode, CSM Disabled.              | Gelip [#46](https://github.com/FlyGoat/CSMWrap/issues/46) |
| `v1.2.1`               | Gigabyte B860 DS3H                        | -                      | -                               | -                  | -                     | Does Not Work       | CSMWrap does not detect USB-mounted OS; legacy boot path fails.                                                      | dietmarpapagei1 [#48](https://github.com/FlyGoat/CSMWrap/issues/48) |
| `v1.2.0`               | Microsoft Surface Pro 1                   | -                      | -                               | -                  | -                     | Does Not Work       | CSMWrap hangs on init; no legacy handoff; UEFI touch/firmware conflicts.                                             | 2W10 [#25](https://github.com/FlyGoat/CSMWrap/issues/25) |

### Virtual Machines

| CSMWrap Version | VM Platform | Machine Type | UEFI Firmware | Legacy OS             | Result          | Notes                                                                     | Reported By |
|-----------------|-------------|--------------|---------------|-----------------------|-----------------|---------------------------------------------------------------------------|-------------|
| `WIP`           | `WIP`       | `WIP`        | `WIP`         | `WIP`                 | `WIP`           | `WIP`                                                                     | `WIP`       |

---

**Disclaimer:** This list focuses on configurations with compatibility issues reported by users and is provided for informational purposes only. Success or failure on your specific system is not guaranteed, even if a similar configuration is listed.  

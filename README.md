# Hello World, I'm Henri a 90's Polytech.

**Applied AI Engineer · Cybersecurity · Robotics · Simulation Engineering**

I build tools to reproduce software failures, trace their causes, and test whether a fix holds up. My work ranges from Linux device drivers to simulated robots and spacecraft software.

I’m especially interested in what happens when a simulation and real hardware disagree. That’s often where I find the next test worth writing.

[Website](https://henrialfonso.com) · [X / @HardAtWorkHenri](https://x.com/HardAtWorkHenri)

## Open-source contributions

### Linux kernel

I fixed a USB control request in the Linux `igorplugusb` driver. The driver was passing the address of a pointer where the USB subsystem expected the setup packet itself. The kernel’s automated testing service, syzbot, reported the problem and verified the fix.

[Upstream commit](https://github.com/torvalds/linux/commit/171022c7d594c133a45f92357a2a91475edabe20) · [CVE-2026-64240](https://www.cve.org/CVERecord?id=CVE-2026-64240)

### NVIDIA Isaac Sim

I reproduced two USD-to-URDF export issues involving visible collision geometry and missing UDIM textures. I submitted fixes and five regression tests in PR #800.

[NVIDIA confirmed that its internal implementation combined fixes from PRs #774 and #800.](https://github.com/isaac-sim/IsaacSim/issues/709#issuecomment-5941127838)

## Independent research and development

- **Mission Lab** — I use NASA’s open-source F´ framework to study how software responds to simulated hardware failures. In one local experiment, I compared two revisions of the UART driver across eight configuration failures, checking whether each reported the failed step and preserved the original error code.
- **Terrain Surf** — I built a browser-based tool for exploring Jezero Crater on Mars. It connects a 3D rover view with orbital maps, elevation profiles, and route comparisons. [Explore the terrain](https://terrain.surf) · [Source code](https://github.com/MrHenriA/terrain-surf)
- **Robotics and digital twins** — I compare simulated behavior with physical prototypes, including an Arduino rover I control from a browser.
- **Applied AI and cybersecurity** — I develop agent workflows for automation, vulnerability research, and software assurance.

## Tools and interests

| Area | Technologies and methods |
| --- | --- |
| Applied AI | Language models, MCP, retrieval-augmented generation, agent workflows |
| Cybersecurity | Linux, vulnerability research, NIST Risk Management Framework |
| Robotics | NVIDIA Isaac Sim, URDF, Arduino |
| Simulation | OpenFOAM, GMAT, Basilisk |
| 3D engineering | Blender, Houdini, CAD, OpenUSD |
| Development | Python, C++, JavaScript, PostgreSQL |

## Certifications

- CISSP
- AAISM
- NVIDIA-Certified Associate – OpenUSD Foundations and Workflows (NCA-OFW)

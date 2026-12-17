# Hello World, I'm Henri Alfonso, a '90s Polytech.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/profile-night.webp"><source media="(prefers-color-scheme: light)" srcset="assets/profile-day.webp"><img alt="HardAtWorkHenri · Applied AI Engineer · Cybersecurity, Robotics and Simulation" width="100%" src="assets/profile-day.webp"></picture>

I’m an applied AI engineer based in the Lehigh Valley, Pennsylvania. I build tools to reproduce software failures, trace their causes, and test whether a fix holds up. My work spans Linux device drivers, robotics simulation, and spacecraft software.

I’m especially interested in what happens when a simulation and real hardware disagree. That’s often where I find the next test worth writing.

[Website](https://henrialfonso.com) · [X / @HardAtWorkHenri](https://x.com/HardAtWorkHenri)

## Robotics and simulation

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/rover-perception-detail-still.webp"><img width="100%" src="assets/samples/rover-perception.webp" alt="Teal camera frustum and amber LiDAR rays sweep past an obstacle as the rover turns."></picture><br>
      <strong>Rover perception</strong>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/wheel-mud-detail-still.webp"><img width="100%" src="assets/samples/wheel-mud.webp" alt="A turning wheel pushes simulated mud aside and leaves a curved rut."></picture><br>
      <strong>Wheel through mud</strong>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/dam-break-stages-detail-still.webp"><img width="100%" src="assets/samples/dam-break-stages.webp" alt="Four simultaneous dam-break views show the bollard test, OpenFOAM, FluidX3D and the Houdini render."></picture><br>
      <strong>Dam break</strong>
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/vr-controller-detail-still.webp"><img width="100%" src="assets/samples/vr-controller.webp" alt="In the headset view, the tracked VR controller moves as the robot arm reaches toward the orange block."></picture><br>
      <strong>VR teleoperation</strong>
    </td>
  </tr>
</table>

**Larger views**

<details>
  <summary>Camera and LiDAR in Isaac Sim</summary>
  <p><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/rover-perception-detail-still.webp"><img width="100%" loading="lazy" src="assets/samples/rover-perception-detail.webp" alt="Teal camera frustum and amber LiDAR rays sweep past an obstacle as the rover turns."></picture></p>
</details>

<details>
  <summary>Wheel through simulated mud in Houdini Vellum</summary>
  <p><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/wheel-mud-detail-still.webp"><img width="100%" loading="lazy" src="assets/samples/wheel-mud-detail.webp" alt="A turning wheel pushes simulated mud aside and leaves a curved rut."></picture></p>
</details>

<details>
  <summary>Dam break in OpenFOAM, FluidX3D and Houdini</summary>
  <p><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/dam-break-stages-detail-still.webp"><img width="100%" loading="lazy" src="assets/samples/dam-break-stages-detail.webp" alt="Four simultaneous dam-break views show the bollard test, OpenFOAM, FluidX3D and the Houdini render."></picture></p>
</details>

<details>
  <summary>Robot arm control from inside the VR headset</summary>
  <p><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/samples/vr-controller-detail-still.webp"><img width="100%" loading="lazy" src="assets/samples/vr-controller-detail.webp" alt="In the headset view, the tracked VR controller moves as the robot arm reaches toward the orange block."></picture></p>
</details>

## Open-source contributions

### Linux kernel

I fixed a USB control request in the Linux `igorplugusb` driver. The driver was passing the address of a pointer where the USB subsystem expected the setup packet itself. The kernel’s automated testing service, syzbot, reported the problem and verified the fix.

[Upstream commit](https://github.com/torvalds/linux/commit/171022c7d594c133a45f92357a2a91475edabe20) · [CVE-2026-64240](https://www.cve.org/CVERecord?id=CVE-2026-64240)

### NVIDIA Isaac Sim

I reproduced two USD-to-URDF export issues involving visible collision geometry and missing UDIM textures. I submitted fixes and five regression tests in PR #800.

[NVIDIA confirmed that its internal implementation combined fixes from PRs #774 and #800.](https://github.com/isaac-sim/IsaacSim/issues/709#issuecomment-5941127838)

## Independent research and development

- **Mission Lab**<br>
  I use NASA’s open-source F´ framework to study how software responds to simulated hardware failures. In one local experiment, I compared two revisions of the UART driver across eight configuration failures, checking whether each reported the failed step and preserved the original error code.
- **Terrain Surf**<br>
  I built a browser-based tool for exploring Jezero Crater on Mars. It connects a 3D rover view with orbital maps, elevation profiles, and route comparisons. It won **Most Innovative Solution** at the 2026 NASA Space Apps Challenge in Philadelphia and was selected as a [Global Nominee](https://www.spaceappschallenge.org/2026/find-a-team/henri-alfonso/). [Explore the terrain](https://terrain.surf) · [Watch the 30-second demo](https://terrain.surf/demo.html) · [Source code](https://github.com/MrHenriA/terrain-surf)
- **Robotics and digital twins**<br>
  I compare simulated behavior with physical prototypes, including an Arduino rover I control from a browser.
- **Applied AI and cybersecurity**<br>
  I develop agent workflows for automation, vulnerability research, and software assurance.

## Tools and interests

| Area | Technologies and methods |
| --- | --- |
| Applied AI | Language models, MCP, retrieval-augmented generation, agent workflows |
| Cybersecurity | Linux, vulnerability research, NIST Risk Management Framework |
| Robotics | NVIDIA Isaac Sim, URDF, Arduino |
| Simulation | NVIDIA Isaac Sim, OpenFOAM, GMAT, Basilisk |
| 3D engineering | Blender, Houdini, CAD, OpenUSD |
| Development | Python, C++, JavaScript, PostgreSQL |

## Certifications and credentials

- [CISSP and AAISM on Credly](https://www.credly.com/users/henri-alfonso)
- [NVIDIA-Certified Associate in OpenUSD Foundations and Workflows (NCA-OFW)](https://www.credential.net/dac6a887-09e0-4e1b-b436-7f59b8071cc9)
- [OpenAI Partner Network credentials](https://oaipartnernetwork.credential.net/profile/henrialfonso598017/wallet) · ChatGPT Solutions Practitioner, OpenAI Cyber Solutions Practitioner, OpenAI Cyber Deployment Practitioner, and OpenAI Foundational Knowledge

**OpenAI Partner Network membership** · Select tier, confirmed October 2026.

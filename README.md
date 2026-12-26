<p align="center">
  <img src="https://raw.githubusercontent.com/gadmin2151/gadmin2151/main/assets/profile-banner.svg" alt="Gheorghe Pleșca — infrastructure, self-hosted software and product architecture" width="100%" />
</p>

<p align="center">
  <a href="https://cv.gadmin.md"><strong>CV · experience</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/gheorghe-plesca-891006218/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://27g.md"><strong>27G · products</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/gadmin2151?tab=repositories"><strong>Public repositories</strong></a> &nbsp;·&nbsp;
  <a href="#how-i-build"><strong>How I build</strong></a>
</p>

### From infrastructure to useful software

I'm **Gheorghe Pleșca**, a DevOps / infrastructure engineer. I work with Linux servers, networking, containers and self-hosted services, and design software around practical operational needs.

In my professional work, I help deploy and operate **SiMBA / C&Mon!**, which monitors utility meters over LoRaWAN. I coordinate technical requirements and integrations across software and embedded teams. In retail, I work with developers on connecting Linux POS and scales with systems such as 1C.

The projects below show how I approach repeatable deployments, controlled changes, and software people can operate themselves.

### Selected public projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/gadmin2151/ambergate">01 / AmberGate</a></h3>
      <p><strong>Your applications. One gateway.</strong></p>
      <p>A self-hosted Nginx gateway for Docker applications: domain routing, outbound remote agents, TLS and traffic monitoring.</p>
      <p><code>Nginx</code> <code>Docker</code> <code>Python</code></p>
      <a href="https://github.com/gadmin2151/ambergate">Explore the gateway →</a> · <a href="https://github.com/gadmin2151/ambergate/blob/main/.github/workflows/docker.yml">Build and checks</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/gadmin2151/OpenMikroRout">02 / OpenMikroRout</a></h3>
      <p><strong>Controlled network changes.</strong></p>
      <p>Linux IPv4 routing with WireGuard, firewall/NAT, VLANs and DHCP. Configuration preview, controlled apply and rollback, with nDPI traffic diagnostics.</p>
      <p><code>Linux</code> <code>WireGuard</code> <code>iptables</code></p>
      <a href="https://github.com/gadmin2151/OpenMikroRout">Explore the router →</a> · <a href="https://github.com/gadmin2151/OpenMikroRout/blob/main/.github/workflows/ci.yml">Build and checks</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/gadmin2151/sshi">03 / SSHI</a></h3>
      <p><strong>SSH through Iroh.</strong></p>
      <p>SSH, SFTP and port forwarding through an Iroh relay to a standard OpenSSH server. A Rust transport and CLI, with desktop clients and packaged releases for Linux, macOS and Windows.</p>
      <p><code>Rust</code> <code>Iroh</code> <code>OpenSSH</code></p>
      <a href="https://github.com/gadmin2151/sshi">Explore the connection tools →</a> · <a href="https://github.com/gadmin2151/sshi/blob/main/.github/workflows/release.yml">Build and checks</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/gadmin2151/Finora">04 / Finora</a></h3>
      <p><strong>A clearer picture of your money.</strong></p>
      <p>Self-hosted personal finance with receipt scanning, shared workspaces, a web interface and a native Android application.</p>
      <p><code>FastAPI</code> <code>PostgreSQL</code> <code>Kotlin</code></p>
      <a href="https://github.com/gadmin2151/Finora">Explore the workspace →</a> · <a href="https://github.com/gadmin2151/Finora/blob/main/.github/workflows/ci.yml">Build and checks</a>
    </td>
  </tr>
</table>

### More public projects

See the rest of my public projects, from Android telephony to self-hosted business tools.

| Project                                                        | What it does                                                                           | Delivery                                       |
| :------------------------------------------------------------- | :------------------------------------------------------------------------------------- | :--------------------------------------------- |
| [Free SIM PBX](https://github.com/gadmin2151/FreeSimPBX) | Android gateway that bridges voice calls from a SIM to SIP clients or FreePBX. Documented target: Pixel 8. | [Setup and device checks](https://github.com/gadmin2151/FreeSimPBX/blob/main/PIXEL8.md) · [CI](https://github.com/gadmin2151/FreeSimPBX/blob/main/.github/workflows/ci.yml) |
| [27G Freelance](https://github.com/gadmin2151/27G-Freelans) | Self-hosted CRM for time tracking and reconciliation, with separate client and payer portals. | Docker Compose · HTTP API · MCP |
| [27G-StorageS3](https://github.com/gadmin2151/27G-StorageS3)   | Experimental self-hosted storage with a partial S3 API, web console and storage nodes. | Docker Compose · persistence and update checks |
| [Cool Assist Ai](https://github.com/gadmin2151/cool-assist-Ai) | Meeting recording and transcription with macOS, Android and Electron clients.          | CI build checks · installer packaging          |
| [ParkedTube](https://github.com/gadmin2151/ParkedTube)         | YouTube for supported Android Auto parked-app screens.                                 | Docker builds · signed APK and SHA-256         |

### Tools I work with

| Layer                    | Tools                                               |
| :----------------------- | :-------------------------------------------------- |
| Systems & virtualization | Linux · Debian / Ubuntu · Proxmox · KVM             |
| Containers & delivery    | Docker · Compose · Git · GitHub Actions · GHCR      |
| Networking & access      | MikroTik · UniFi · WireGuard · Nginx · TLS          |
| Operations & automation  | Zabbix · Graylog · Bash · REST APIs · documentation |

### How I build

**My role:** product ideas, architecture, requirements, technical decisions and directing implementation.

Most of my GitHub projects were designed by me; **Codex / ChatGPT implemented most of their code**. I make that collaboration explicit: the project design and direction are my contribution, and AI assists with implementation.

<p align="center"><sub>Practical systems. Clear decisions. Software you can run yourself.</sub></p>

# Fiber Connectivity, EPON & ONU-Based CCTV Access

## Scope

Reference material for optical-fiber connectivity across buildings, floors, factory blocks and remote sites. It covers point-to-point optical links and passive optical access designs used to extend CCTV connectivity over longer distances.

## Typical Link Components

- Single-mode or multimode optical fiber, selected for distance and optics compatibility.
- SFP/SFP+ transceivers with matching wavelength, speed and optical budget.
- Fiber patch panels, ODFs, pigtails and patch cords.
- Managed aggregation and access switches with compatible optical interfaces.
- EPON OLT, passive optical splitters and compatible EPON ONUs where a point-to-multipoint access design is appropriate.
- Media converters only where a switch fiber port is not available or operationally justified.
- UPS-backed OLT, aggregation switches and remote ONU/PoE cabinets as required by the site availability design.

## EPON Architecture for Multi-Site CCTV

An Ethernet Passive Optical Network (EPON) can provide a point-to-multipoint optical access layer between a central equipment room and distributed factory buildings or camera zones.

**Typical logical path:**

`CCTV Core / Aggregation Switch` → `EPON OLT` → `Feeder Fiber` → `Passive Optical Splitter` → `Distribution Fiber` → `EPON ONU` → `Ethernet / PoE Access Switch` → `IP Cameras`

Key design considerations:

- Confirm that the OLT and ONUs support the same EPON standard, vendor interoperability requirements, optical class, wavelength plan and management features.
- Select splitter ratio and cascade design from the required ONU count, optical power budget, fiber distance and engineering margin. A higher split ratio reduces the optical power available to each endpoint.
- Calculate the end-to-end optical loss, including fiber attenuation, splitter insertion loss, connectors, splices and design margin. Validate received optical levels against the transceiver/ONU specifications.
- Treat PON bandwidth as shared capacity. Engineer the OLT uplink, PON port capacity, DBA/service profiles and oversubscription against the aggregate camera bitrate and expected concurrent viewing/export traffic.
- Map CCTV VLANs consistently across OLT, ONU and downstream switches. Confirm VLAN tagging/translation behavior, isolation and management-plane access on the exact vendor platform.
- Use a dedicated CCTV service profile and restrict access between camera networks, user networks and management networks.
- Plan OLT power, cooling, UPS runtime, spare PON capacity, spare strands and replacement ONU availability.
- Design resilience deliberately. A single feeder, splitter path, OLT chassis or remote power supply can be a shared failure point. Use diverse routes, protected uplinks or supported dual-homing only where the selected platform and topology genuinely support them.
- Keep an as-built record of OLT/PON port, splitter location and ratio, fiber core, ONU identity, site/building, VLAN, switch and camera-zone mapping.

EPON is not automatically the best option for every site. Compare it with dedicated point-to-point fiber links based on bandwidth guarantees, fault isolation, growth, equipment support, operational complexity and lifecycle cost.

## ONU-Based Camera Connectivity

An ONU normally terminates the optical PON connection and presents one or more Ethernet interfaces to the local network. For standard IP cameras, the common arrangement is:

1. EPON OLT connects to the passive optical distribution network.
2. A compatible ONU is installed in the remote factory building, floor or camera-zone cabinet.
3. The ONU Ethernet port connects to a managed PoE switch, unless the selected ONU has suitable integrated PoE ports explicitly rated for the camera load.
4. IP cameras connect to PoE access ports on that switch.
5. The switch carries the assigned CCTV VLAN over the ONU/PON path toward the CCTV aggregation and NVR/VMS network.

Important implementation points:

- **Fiber does not provide camera power.** Confirm PoE standard, per-port budget and total switch power budget for all connected cameras. Size local UPS and power distribution accordingly.
- Confirm ONU Ethernet speed and port count. Avoid placing more camera bitrate on an ONU uplink than its Ethernet interface and provisioned PON service can sustain.
- Calculate bandwidth using each camera's configured average and peak stream bitrate, including secondary streams, audio, metadata and protocol overhead. Allow headroom for bursts and concurrent live viewing/playback.
- Configure VLAN trunk/access behavior deliberately at both ends. Validate tagged and untagged frames, management VLAN separation and allowed VLAN lists.
- Prefer a routed or tightly controlled Layer 2 design between sites. Avoid extending large, unrestricted broadcast domains across all factory locations.
- Assign stable management addressing and inventory each ONU by serial number, OLT/PON port, physical location and downstream switch.
- Monitor ONU registration/online state, optical receive power, Ethernet link state, errors, PON utilization and downstream switch/PoE health where the platform exposes these metrics.
- For remote cabinets, plan environmental protection, earthing/surge protection, ventilation, physical security and UPS runtime.
- Test loss of feeder fiber, splitter branch, ONU power, PoE switch and OLT uplink. Document alarm visibility, recovery behavior and any local recording fallback.
- Do not assume every EPON ONU supports PoE, VLAN transparency, required throughput or interoperability with every OLT. Verify the exact models and firmware before procurement.

## Design Checklist

1. Identify endpoints, route, distance and fiber type.
2. Confirm available strands, connector type and patch-panel mapping.
3. Match both-end transceiver speed, wavelength, fiber type and reach.
4. Verify optical transmit/receive levels against transceiver specifications.
5. For EPON, validate OLT/ONU compatibility, splitter ratio, optical budget and PON capacity.
6. Define CCTV VLANs, management access and uplink redundancy.
7. Calculate PoE requirements at camera access switches; fiber does not deliver PoE.
8. Label both ends and maintain an as-built fiber/ONU schedule.
9. Test link, throughput, packet loss, optical levels and failover where applicable.

## Troubleshooting

| Symptom | Checks |
|---|---|
| No point-to-point link | SFP seating, compatibility, fiber polarity, patching and port status |
| ONU not registering | OLT PON status, ONU compatibility/serial authorization, optical levels, splitter path and fiber continuity |
| EPON link flaps | Dirty connectors, damaged patch cord, marginal optical levels, power instability and temperature |
| Low PON throughput | PON utilization, DBA/service profile, OLT uplink, ONU Ethernet speed and oversubscription |
| Cameras unreachable | VLAN tagging, routing, ACLs, ONU Ethernet state, switch power and camera status |
| Intermittent video | Uplink congestion, packet loss, optical errors, multicast/unicast behavior and recorder load |
| Cameras reboot or go offline | PoE budget, switch PSU, UPS condition, cable length and camera power draw |

## Safety

Never look into a fiber connector or optical transceiver. Inspect and clean connectors using approved tools and procedures. Follow site safety rules when working in cabinets, risers and outdoor routes.

## Related References

- [CCTV, NVR & Storage Planning](../cctv-nvr/README.md)
- [Network Engineering Portfolio](https://github.com/thnayem/network-engineering-portfolio)
- [System & Server Virtualization Portfolio](https://github.com/thnayem/system-server-virtualization-portfolio)

---

**A note on this documentation:** The technical work and experience behind these notes are mine. Some wording and the way I have organized the material have had AI assistance, mainly to make the writing clearer and save time. The examples, decisions and work described are not AI-generated. I check what I publish and stand behind it.

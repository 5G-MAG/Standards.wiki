This is a list of specifications in the scope of 5G Multicast-Broadcast Services.

# Main specifications
![image](https://github.com/5G-MAG/Standards/assets/87380947/dc619ba5-afce-4004-be3c-3cd1a89fe0d7)

## Channels and signals
* PSS/SSS/PBCH(MIB):
  * Physical-layer Cell Identity (PCI)
  * MIB
* PDCCH
* PDSCH (SIB20/SIB21/MCCH):
  * SIB20
  * SIB21
  * MCCH
* PDSCH (MTCH)

### Control aspects (PSS/SSS/PBCH(MIB) - PDCCH - PDSCH(SIB20/SIB21/MCCH)):
* RRC (38.331)
* PDCP (38.323)
* RLC (38.322)
* MAC (38.321)
* PHY (38.211, 38.212, 38.213, 38.214)

### Data aspects (PDSCH (MTCH)):
* SDAP (37.324)
* PDCP (38.323)
* RLC (38.322)
* MAC (38.321)
* PHY (38.211, 38.212, 38.213, 38.214)

### Interfaces
* Xn (38.420,38.423): Connect two gNBs
* NG (38.410,38.413): NG-c = N2 (AMF); NG-u = N3 (UPF)
* F1 (38.470,38.473): F1-c (PDCP-c to RLC); F1-u (PDCP-u to RLC)
* E1 (38.460,38.463): CU-CP (RRC + PDCP-c) to CU-UP (SDAP + PDCP-u)

# Profiling: Control Plane
## RRC: MBS Broadcast
### Acquisition of MBS Broadcast information via MCCH
* Procedures in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9**
  * Acquisition of MCCH: via SIB20, included in SIBTypeInfo in SIB1. MMCH transmission indicated via PDCCH (MCCH-RNTI)
  * Configuration information in MCCH via _MBSBroadcastConfiguration_
* Definition of _SIB20_ in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 6.2.2**: SIB20 contains the information required to acquire the MCCH/MTCH configuration for MBS broadcast
  * cfr-ConfigMCCH-MTCH. Common frequency resource used for MCCH and MTCH reception. 
  * mcch-WindowDuration, mcch-ModificationPeriod, mcch-RepetitionPeriodAndOffset, mcch-WindowStartSlot
* Definition of _MBSBroadcastConfiguration_ in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 6.2.2**: The MBSBroadcastConfiguration message contains the control information applicable for MBS broadcast services transmitted via broadcast MRB
  * pdsch-ConfigMTCH. Provides parameters for acquiring the PDSCH for MTCH. When this field is absent, the UE shall use parameters in pdsch-ConfigMCCH to acquire the PDSCH for MTCH
  * mbs-SessionInfoList. Provides the configuration of each MBS session provided by MBS broadcast in the current cell.
  * mbs-NeighbourCellList. List of neighbour cells providing one or more MBS broadcast services via broadcast MRB that are provided by the current cell. This field is used by the UE together with mtch-NeighbourCell field signalled for each MBS session in the corresponding MBS-SessionInfo.
* MBS information elements in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 6.3.6**

### Broadcast MRB configuration
* Procedures in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9.3**
* Broadcast MRB establishment in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9.3.3**
  * Upon a broadcast MRB establishment, the UE shall:
    * establish a PDCP entity and an RLC entity in accordance with MRB-InfoBroadcast for this broadcast MRB included in the MBSBroadcastConfiguration message and the configuration specified in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 9.1.1.7**;
    * configure the MAC layer in accordance with the mtch-SchedulingInfo (if included);
    * configure the physical layer in accordance with the mbs-SessionInfoList, searchSpaceMTCH, and pdsch-ConfigMTCH, applicable for the broadcast MRB;
    * receive DL-SCH on the cell where the MBSBroadcastConfiguration message was received for the established broadcast MRB using g-RNTI and mtch-SchedulingInfo (if included) in this message for this MBS broadcast service;
    * if an SDAP entity with the received mbs-SessionId does not exist:
      * establish an SDAP entity as specified in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) clause 5.1.1**.
      * indicate the establishment of the user plane resources for the mbs-SessionId to upper layers.

* Broadcast MRB release in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9.3.4**
  * Upon broadcast MRB release for MBS broadcast service, the UE shall:
    * release the PDCP entity, RLC entity as well as the related MAC and physical layer configuration;
    * if the SDAP entity associated with the corresponding mbs-SessionId has no associated MRB:
      * release the SDAP entity, as specified in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) clause 5.1.2**;
      * indicate the release of the user plane resources for the mbs-SessionId to upper layers.

## PDCP: MBS Broadcast
* Procedures in **[3GPP TS 38.323](https://www.3gpp.org/DynaReport/38323.htm) Clause 5**
  * A PDCP entity associated with MRB can be configured by upper layers *[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm)** to use header compression. 
  * Protocol data units, formats, and parameters in **[3GPP TS 38.323](https://www.3gpp.org/DynaReport/38323.htm) Clause 6**
  * State variables, constants, and timers in **[3GPP TS 38.323](https://www.3gpp.org/DynaReport/38323.htm) Clause 7**

## RLC: MBS Broadcast
* Procedures in **[3GPP TS 38.322](https://www.3gpp.org/DynaReport/38322.htm)**
  * UM RLC entity in **[3GPP TS 38.322](https://www.3gpp.org/DynaReport/38322.htm) Clause 4.2.1.2**
  * Variables, constants, and timers in **[3GPP TS 38.322](https://www.3gpp.org/DynaReport/38322.htm) Clause 7**

## MAC: MBS Broadcast
* MCCH within DL-SCH in **[3GPP TS 38.321](https://www.3gpp.org/DynaReport/38321.htm) Clause 5.3**
* Value of LCID for MBS broadcast on DL-SCH in **[3GPP TS 38.321](https://www.3gpp.org/DynaReport/38321.htm) Table 6.2.1-1c**
* RNTI values MCCH-RNTI = FFFD in **[3GPP TS 38.321](https://www.3gpp.org/DynaReport/38321.htm) Table 7.1-1**

# Profiling: User Plane
## SDAP: MBS Broadcast
* SDAP architecture in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) Clause 4.2**
  * The SDAP sublayer is configured for MRBs by RRC. The SDAP sublayer maps MBS QoS flows to MRBs (mapping between an MBS QoS flow and an MRB for DL).
* Data transfer DL in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) Clause 5.2.2**
  * At the reception of an SDAP data PDU from lower layers for a QoS flow, the receiving SDAP entity shall:
    * if this SDAP data PDU is received from an MRB, retrieve the SDAP SDU from the DL SDAP data PDU as specified in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) Clause 6.2.2.1**
* Data PDU wihtout SDAP header in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) Clause 6.2.2.1**



Procedures in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9**
  * Acquisition of MCCH: via SIB20, included in SIBTypeInfo in SIB1. MMCH transmission indicated via PDCCH (MCCH-RNTI)
  * Configuration information in MCCH via _MBSBroadcastConfiguration_
* Definition of _SIB20_ in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 6.2.2**: SIB20 contains the information required to acquire the MCCH/MTCH configuration for MBS broadcast
  * cfr-ConfigMCCH-MTCH. Common frequency resource used for MCCH and MTCH reception. 
  * mcch-WindowDuration, mcch-ModificationPeriod, mcch-RepetitionPeriodAndOffset, mcch-WindowStartSlot
* Definition of _MBSBroadcastConfiguration_ in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 6.2.2**: The MBSBroadcastConfiguration message contains the control information applicable for MBS broadcast services transmitted via broadcast MRB
  * pdsch-ConfigMTCH. Provides parameters for acquiring the PDSCH for MTCH. When this field is absent, the UE shall use parameters in pdsch-ConfigMCCH to acquire the PDSCH for MTCH
  * mbs-SessionInfoList. Provides the configuration of each MBS session provided by MBS broadcast in the current cell.
  * mbs-NeighbourCellList. List of neighbour cells providing one or more MBS broadcast services via broadcast MRB that are provided by the current cell. This field is used by the UE together with mtch-NeighbourCell field signalled for each MBS session in the corresponding MBS-SessionInfo.
* MBS information elements in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 6.3.6**

### Broadcast MRB configuration
* Procedures in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9.3**
* Broadcast MRB establishment in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9.3.3**
  * Upon a broadcast MRB establishment, the UE shall:
    * establish a PDCP entity and an RLC entity in accordance with MRB-InfoBroadcast for this broadcast MRB included in the MBSBroadcastConfiguration message and the configuration specified in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 9.1.1.7**;
    * configure the MAC layer in accordance with the mtch-SchedulingInfo (if included);
    * configure the physical layer in accordance with the mbs-SessionInfoList, searchSpaceMTCH, and pdsch-ConfigMTCH, applicable for the broadcast MRB;
    * receive DL-SCH on the cell where the MBSBroadcastConfiguration message was received for the established broadcast MRB using g-RNTI and mtch-SchedulingInfo (if included) in this message for this MBS broadcast service;
    * if an SDAP entity with the received mbs-SessionId does not exist:
      * establish an SDAP entity as specified in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) clause 5.1.1**.
      * indicate the establishment of the user plane resources for the mbs-SessionId to upper layers.

* Broadcast MRB release in **[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm) Clause 5.9.3.4**
  * Upon broadcast MRB release for MBS broadcast service, the UE shall:
    * release the PDCP entity, RLC entity as well as the related MAC and physical layer configuration;
    * if the SDAP entity associated with the corresponding mbs-SessionId has no associated MRB:
      * release the SDAP entity, as specified in **[3GPP TS 37.324](https://www.3gpp.org/DynaReport/37324.htm) clause 5.1.2**;
      * indicate the release of the user plane resources for the mbs-SessionId to upper layers.

## PDCP: MBS Broadcast
* Procedures in **[3GPP TS 38.323](https://www.3gpp.org/DynaReport/38323.htm) Clause 5**
  * A PDCP entity associated with MRB can be configured by upper layers *[3GPP TS 38.331](https://www.3gpp.org/DynaReport/38331.htm)** to use header compression. 
  * Protocol data units, formats, and parameters in **[3GPP TS 38.323](https://www.3gpp.org/DynaReport/38323.htm) Clause 6**
  * State variables, constants, and timers in **[3GPP TS 38.323](https://www.3gpp.org/DynaReport/38323.htm) Clause 7**

## RLC: MBS Broadcast
* Procedures in **[3GPP TS 38.322](https://www.3gpp.org/DynaReport/38322.htm)**
  * UM RLC entity in **[3GPP TS 38.322](https://www.3gpp.org/DynaReport/38322.htm) Clause 4.2.1.2**
  * Variables, constants, and timers in **[3GPP TS 38.322](https://www.3gpp.org/DynaReport/38322.htm) Clause 7**

## MAC: MBS Broadcast
* MCCH within DL-SCH in **[3GPP TS 38.321](https://www.3gpp.org/DynaReport/38321.htm) Clause 5.3**
* Value of LCID for MBS broadcast on DL-SCH in **[3GPP TS 38.321](https://www.3gpp.org/DynaReport/38321.htm) Table 6.2.1-1c**
* RNTI values MCCH-RNTI = FFFD in **[3GPP TS 38.321](https://www.3gpp.org/DynaReport/38321.htm) Table 7.1-1**
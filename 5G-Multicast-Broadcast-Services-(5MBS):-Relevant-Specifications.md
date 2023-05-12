This is a list of specifications in the scope of 5G Multicast-Broadcast Services.

## Main specifications
![image](https://github.com/5G-MAG/Standards/assets/87380947/dc619ba5-afce-4004-be3c-3cd1a89fe0d7)

## MBS Broadcast
### Channels and signals
* PSS/SSS/PBCH(MIB):
  * Physical-layer Cell Identity (PCI)
  * MIB

* PDCCH:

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
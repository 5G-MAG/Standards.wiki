# Agenda

1. Quick update on 5G-MAG activities and 5G-MAG Reference Tools
2. Quick summary of progress on issues at SA4#125 Gothenburg.
3. Discussion topics.

# Issues to be covered at the session

See [Kanban board](https://github.com/5G-MAG/Standards/projects/2) for overview of open issues.


## TS 26.247 - Progressive Download and Dynamic Adaptive Streaming over HTTP (3GP-DASH)

### Issues resolved at SA#101 Bangalore

- [#79](/5G-MAG/Standards/issues/79) 5GMSd - QoE Metrics Reporting - Inconsistency with `HTTPList`.

Published as TS 26.247 [V16.8.1](https://www.3gpp.org/ftp/Specs/archive/26_series/26.247/26247-g81.zip) and [V17.4.1](https://www.3gpp.org/ftp/Specs/archive/26_series/26.247/26247-h41.zip).

### New issues targeting approval at SA#102 Edinburgh

None.


## TS 26.346 - MBMS; Protocols and codecs

### Issues resolved at SA#101 Bangalore

None.

### New issues targeting approval at SA#102 Edinburgh

- [#87](/5G-MAG/Standards/issues/87) 3GPP TS 26.346 - Wrong RFC referenced for "Compact No-Code" FEC
  - [RFC 5052](https://datatracker.ietf.org/doc/rfc5052/) is referenced instead of [RFC 5445](https://datatracker.ietf.org/doc/rfc5445/) (or its precursor [RFC 3695](https://datatracker.ietf.org/doc/rfc3695/)).


## TS 26.501 - 5G Media Streaming (5GMS); General description and architecture

### Issues resolved at SA#101 Bangalore

- [#66](/5G-MAG/Standards/issues/66) TS26.501 Clarification - Appropriate network entity for metrics error reports.
- [#75](/5G-MAG/Standards/issues/75) Confusion over "nominal time period" validity for Network Assistance throughput estimations and delivery boosts

Published as TS 26.501 [V16.12.0](https://www.3gpp.org/ftp/Specs/archive/26_series/26.501/26501-gc0.zip), [V17.7.0](https://www.3gpp.org/ftp/Specs/archive/26_series/26.501/26501-h70.zip) and [18.3.1](https://www.3gpp.org/ftp/Specs/archive/26_series/26.501/26501-i31.zip).

### New issues targeting approval at SA#102 Edinburgh

None.


## TS 26.512 - 5G Media Streaming (5GMS); Protocols

### Issues resolved at SA#101 Bangalore

- [#65](/5G-MAG/Standards/issues/65) TS26.512 MetricsReportingConfiguration scheme cardinality does not match YAML definition
- [#67](/5G-MAG/Standards/issues/67) TS26.512 - Typo in word "Metrics" - Should be named "metrics".
- [#68](/5G-MAG/Standards/issues/68) TS26.512 - Clarification on the client behavior for the list of metrics which shall be reported
- [#69](/5G-MAG/Standards/issues/69) TS 26.512 - Handling of 3XX HTTP redirects via interface at M2d
- [#71](/5G-MAG/Standards/issues/71) TS26.512 - How to choose a address from *clientConsumptionReportingConfiguration.serverAddresses* array for consumption reporting
- [#73](/5G-MAG/Standards/issues/73) TS26.512 - Consumption reporting: How is *aspId* for POST URL generated?- [#74](/5G-MAG/Standards/issues/74) Possible inconsistency in specification of Service Data Flow Description
- [#76](/5G-MAG/Standards/issues/76) TS 26.512: *NetworkAssistanceSession* Request body not specified in the OpenAPI YAML for M5 *createNetworkAssistanceSession* operation
- [#78](/5G-MAG/Standards/issues/78) 5GMSd - QoE Metrics Reporting - Clarification on sampling rate for buffer level
- [#80](/5G-MAG/Standards/issues/80) 5GMS AF treatment of Network Assistance Session resource
- [#81](/5G-MAG/Standards/issues/81) TS 26.512: Clarification on use of optional properties in NetworkAssistanceSession

Published as TS 26.512 [V16.11.0](https://www.3gpp.org/ftp/Specs/archive/26_series/26.512/26512-gb0.zip) and [V17.6.0](https://www.3gpp.org/ftp/Specs/archive/26_series/26.512/26512-h60.zip).

### Discussions

- ~~[#49](/5G-MAG/Standards/issues/49) Discussion Item: Signaling of DRM information via Service Access Information~~
- ~~[#63](/5G-MAG/Standards/issues/63) Discussion: 5GMSd Network Assistance - Synergy with CTA-Wave Common Media Server Data (CMSD)~~
  - ~~See discussion paper in [S4aI230122](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230122.zip).~~

### Issues previously adopted but carried over from a previous meeting cycle

- [#45](/5G-MAG/Standards/issues/45) Specify methods in the M6 Media Session Handling client API to invoke 5GMS network assistance
  - Maybe something in the next meeting cycle?
- [#61](/5G-MAG/Standards/issues/61) TS 26.512 Policy Template state change events
  - Maybe add something in Rel-18?
- [#82](/5G-MAG/Standards/issues/82) TS 26.512: Media streaming session identifier
  - The need for an identifier that allows UE data (of the same or different types) to be correlated after their exposure as Events.
  - New Rel-18 feature _versus_ essential correction to Rel-17?
  - Need for stage-2 motivation in TS 26.501?

### Rel-18 issues for endorsement at SA4#126 Chicago

- [#42](/5G-MAG/Standards/issues/42) Specify client-facing 5GMS AF host name to be used by Media Session Handler at M5
  - See **TS 26.512 Rel-18 CR0036r2** in [S4aI230150](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230150.zip) clause 6.1A.2.
  - (This change will probably end up in the new TS 26.510 document.)

### New issues targeting approval at SA#102 Edinburgh

#### Recently raised issues for potential adoption by 5G-MAG and 3GPP SA4

- [#90](/5G-MAG/Standards/issues/90) 5GMSd - Consumption Reporting - Clarification on duration property
- [#91](/5G-MAG/Standards/issues/91) Clarification of *ConsumptionReportingUnit.mediaEndpointAddress* ambiguity
  - Discussion on the value of reporting endpoint address of both ends of reference point M4.
- [#97](/5G-MAG/Standards/issues/97) TS 26.512 - Value of *mediaPlayerEntry* and *mediaConsumed* in Definition of ConsumptionReport format
  - Discussion on virtues of explicitly specifying population of consumption reports for HLS-based media streaming sessions.

#### Issues already tackled in TS 26.512 CR0054:

See **TS 26.512 Rel-17 CR0054** in [S4aI230145](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230145.zip).

1. [#86](/5G-MAG/Standards/issues/86) TS 26.512: Fix inconsistent name of client metrics reporting configuration property in Service Access Information
   - Corrected simple typo in YAML.
2. [#88](/5G-MAG/Standards/issues/88) TS 26.512 - Use of Read-only mandatory fields in *PolicyTemplate* resource
   - Piloted use of *readOnly* YAML directive.
3. [#89](/5G-MAG/Standards/issues/89) TS 26.512 - Make *externalReference* and *applicationSessionContext* optional properties of *PolicyTemplate* resource
4. [#93](/5G-MAG/Standards/issues/93) M5 Service Access Information - Inconsistency with *ConsumptionReportingConfiguration.accessReporting*
5. [#94](/5G-MAG/Standards/issues/94) Inadvisable use of response code 422 (Unprocessable Entity) by 5GMS AF at reference point M1
   - Replaced with different HTTP response codes.
7. [#95](/5G-MAG/Standards/issues/95) Unclear binding between *externalReference* and Policy Template identifier in M5 Service Access Information
   - Introduced new *policyTemplateBindings* array to explicitly bind an external reference to a Policy Template identifier.
8. [#96](/5G-MAG/Standards/issues/96) TS 26.512: M1 *ConsumptionReportingConfiguration.reportingInterval* value range not present in the OpenAPI YAML
   - Updated YAML to specify *reportingInterval* > 0.
12. [#33](/5G-MAG/Standards/issues/33) Use of *aspId* and *externalApplicationId* in *M1_ProvisioningSession_createProvisioningSession*
    - Renamed *externalApplicaitonId* to *appId* and clarified need for NEF to map external Application Identifier to internal Application Identifier.


## TS 26.517 - 5G Multicast-Broadcast User Services; Protocols and Formats

### Issues resolved at SA#101 Bangalore

- [#56](/5G-MAG/Standards/issues/56) Specify mechanism for discovery of MBS User Service Announcement by MBS Client
  - Stage-2 procedures clarified during previous meeting cycle in TS 26.502 V17.5.0 clause 5.4.
  - Stage-3 API proposal in **TS 26.517 Rel-17 CR0010r3** in [SP-230916](https://www.3gpp.org/ftp/TSG_SA/TSG_SA/TSGs_101_Bangalore_2023-09/Docs/SP-230916.zip) approved.

Published in TS 26.517 [V17.4.0](https://www.3gpp.org/ftp/Specs/archive/26_series/26.517/26517-h40.zip).

### Issues previously adopted and targeting approval at SA#102 Edinburgh

Most issues are being dealt with (at low priority) in **TS 26.517 Rel-17 CR0001**.

- [#53](/5G-MAG/Standards/issues/53) Applicability of Schedule Description metadata unit in MBS User Service Announcement is inconsistent
  - Proposed clarification included in Qualcomm **TS 26.517 Rel-17 CR0001r11** in [S4aI230117](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230117.zip).
- [#54](/5G-MAG/Standards/issues/54) Add a figure to illustrate JSON-based syntax of MBS User Service Announcement
  - Replacement figure included in Qualcomm **TS 26.517 Rel-17 CR0001r11** in [S4aI230117](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230117.zip).
- [#55](/5G-MAG/Standards/issues/55) Clarify population of Schedule Description metadata unit in MBS User Service Announcement
  - Still not tackled.
  - Wholesale redraft in next revision of **TS 26.517 Rel-17 CR0001** will hopefully flush this issue out.
- [#57](/5G-MAG/Standards/issues/57) Clarification of Byte Range Object Repair
  - Late contribution **TS 26.517 Rel-17 CR0009r2** in [S4-231001](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/TSGS4_124_Berlin/Docs/S4-231001.zip) has been merged into **TS 26.517 Rel-17 CR0001r11** in [S4aI230117](https://www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230117.zip)

### New issues targeting approval at SA#102 Edinburgh

None.


# Date of next meeting

December 2023?
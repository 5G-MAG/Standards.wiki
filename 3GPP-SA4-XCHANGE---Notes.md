# 11/05/2023 - 3GPP SA4 XCHANGE
## Agenda
1. Quick update on 5G-MAG Reference Tools
* Progress implementing the 5G Media Streaming specifications.
* Early plans to implement 5MBS, including MBS User Services.
2. Quick summary of progress on issues at SA4#123-e
* One maintenance CR to TS 26.512 agreed.
* Two maintenance CRs to TS 26.517 endorsed.
3. Look ahead to issues for consideration at SA4#124 Berlin
* Noted CR0001 to TS 26.517 to be resubmitted with XML-based User Service Announcement expunged and replacement figure reinstated.
* One new maintenance CR to TS 26.512 on M5 server endpoint addresses advertised in Service Access Information.
* I have already uploaded a new contribution for this: [S4aI230092](https://urldefense.com/v3/__https:/www.3gpp.org/ftp/TSG_SA/WG4_CODEC/3GPP_SA4_AHOC_MTGs/SA4_MBS/Docs/S4aI230092.zip__;!!HOHtwYw!BPJEAeyXKOnOkBio72lvgS5hZs1b7R-f1gsZS6f0-EvL_l091IWSBn8IBrKs-qmS_UGDkM7ii8ocdwXdmUAUIsE0N4O20qqpZA$) after discussion with Gunnar on the Github issue.
4. Presentation and possible adoption of new issues for submission to SA4#125 Gothenburg
* A couple of new Rel-18 issues targeting TS 26.512.

# 16/03/2023 - 3GPP SA4 XCHANGE
## Background information
### What 5G-MAG does

* Provide **insight into specs** towards development/implementation (https://www.5g-mag.com/tech-xchanges)
* Foster **industry engagement** into applications and services (https://www.5g-mag.com/target2023)
* Support **development** and **implementation** work (https://developer.5g-mag.com)
* Bring specs to life with **demos** and **trials** (https://www.5g-mag.com/tutorials)
* Provide **specification feedback** to 3GPP (https://www.5g-mag.com/standards - https://github.com/5G-MAG/Standards/projects/2)

### 5G-MAG Reference Tools: achievements so far

Contributions: https://www.5g-mag.com/repositories

* Implemented a **Minimum Viable Product** for **5G Media Streaming** based on **downlink Content Hosting**.
  * Recently expanded this to include **5GMS AF provisioning** at reference point M1d and **5GMS AS configuration** at M3d.
* Basic Rel-17 reference implementations of the **5GMSd Application Function** and **5GMSd Application Server** that support the key features of **Content Hosting for downlink media streaming**.
  * Provisioning Sessions, Server Certificates and Content Hosting Configurations can be provisioned in the 5GMSd AF via an implementation of the M1d Provisioning API, complemented by a test client.
  * Server Certificates and Content Hosting Configurations can be configured by the 5GMSd AF in the 5GMSd AS via a simple prototype implementation of an M3d Configuration API, complemented by a test client.
* There are also basic reference implementations of the **Media Player** and **Media Session Handler** for Android.
  * The Media Session Handler, which runs as a shared Android background service, is driven by a basic implementation of the M6 Media Session Handling client API. It can retrieve its configuration for a specific Provisioning Session from the 5GMSd AF using the M5d Service Access Information API.
  Single index.json file that only contains provisioningSessionIDs, mediaPlayerEntry and M5 URL

#### Client-side workflow
1. Once the app starts, the mediaPlayerEntries are populated to the selection dropdown
2. An entry in the dropdown is selected
3. The MediaStreamHandler sends an IPC message to the Media Session Handler Background Service updating the lookup table (mapping between provisioningSessionIDs and mediaPlayerEntries)
4. A stream is selected and the mediaPlayerEntry is send via IPC to the MediaSessionHandler
5. The Media Session Handler Background Service contacts the AF (or a mocked REST server) using the route syntax defined in 26.512 11.2.2: {apiRoot}/3gpp-m5/{apiVersion}/service-access-information/ adding the {provisioningSessionId}. provisioningSessionId derived via lookup table.
6. Once it has received the Service Access Information it sends back an IPC message to the Media Stream Handler with the mediaPlayerEntry
7. The Media Stream Handler plays the MPD defined in mediaPlayerEntry using M7 interface and Exoplayer.
8. Media Stream Handler collects metrics. Metric reporting endpoint to be defined.

### What we intend to do next
* Continue engaging with standards experts in driving specs beyond the writing work.
* Help SA4 spec development based on developers’ feedback. Our GitHub tracker is open to anyone: https://github.com/5G-MAG/Standards/projects/2
  * 5G-MAG and SA4 MBS subworking group have held two joint meetings already (in the run up to SA4#121 Toulouse and SA4#122) and these concentrated on maintenance of TS 26.512 Rel-16 and Rel-17.
  * The changes to that specification agreed recently in Athens are due to go to SA#99 next week for approval and publication, and we have already started to implement them at risk.
  * For the forthcoming meeting cycle, there is a mixture of issues relating to:
    * **TS 26.512**, based on the reference implementation experience.
    * **TS 26.517**, primarily notifying gaps that have been identified.
  * 5G-MAG is aware that both SA4#123-e and SA4#124 Berlin feed into SA#100 Taipei, so the next opportunity to see agreed changes after Easter will be in late June.
* 5G-MAG intends to participate in the upcoming **3GPP Rel-19 Workshops** in our role as Market Representation Partner of 3GPP. We would like to understand the plans for SA4 on such workshops (schedule, thoughts, …)

## Issues to be covered today
See [Kanban board](https://github.com/5G-MAG/Standards/projects/2).

## Next meeting

Thursday, 4th May and Thursday, 11th May fall approximately halfway between SA4#123-e and SA4#124.

Richard is away on 4th May, so **11th May** is preferred.

Date to be confirmed at SA4#123-e.
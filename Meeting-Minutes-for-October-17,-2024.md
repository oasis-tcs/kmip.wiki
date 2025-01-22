### Meeting commenced 17:02 PM US-EST

#### Attendance
|  Name | Organization |
| --- | --- |
|Chevalier, Tim |NetApp |
|Cox, Tony |TC Logic |
|Furlong, Judith |Dell |
|Gaikwad, Deepak |Dell |
|Hudson, Tim |Cryptsoft |
|Marshall, Scott |Cryptsoft |
|Rich, Bruce |Cryptsoft |
|Scott, Greg |Cryptsoft |

- 8 of 11 Eligible Attendees
- 73%
- Quorum Achieved

### Proposed Agenda
- Roll Call
- Approve Agenda
- Review/Approve Minutes (September 5, 2024)
- KMIP 3.0 Status Updates
  - KMIP 3.0 Specification
  - KMIP 3.0 Profiles/Test Cases
  - KMIP 3.0 Usage Guide
- New Business
- Next Meeting
- Call for Additional Attendees
- Adjourn Meeting

### Motion to approve Agenda
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Agenda approved.

### Motion to approve previous meeting minutes from September 5, 2024 
- Tim C moves, Judith F seconds. No objections, abstentions, or comments. Minutes for the September 5, 2024 meeting are approved.

### KMIP 3.0 Status Update
#### KMIP 3.0 Specification
- Tim H uploaded WD17 of the KMIP 3.0 Spec to [KMIP Spec v3.0 WD17 Markup](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72214).
- WD17 adds the required PQC identifiers and the Encapsulate and Decapsulate operations 

#### KMIP 3.0 Profiles/Test Cases
- Tim H uploaded the following test cases covering the ML-KEM (FIPS 203) PQC algorithm:
  - [create-keypair-ml-kem-512-LOG.xml](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72215)
  - [register-keypair-ml-kem-512-LOG.xml](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72216)
  - [encapsulate-ml-kem-512-LOG.xml](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72217)
  - [decapsulate-ml-kem-512-01-LOG.xml](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/calendar/document?document_id=72218)
- The test cases for the ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) PQC algorithms are still being worked on.
- Noted that the various standards and SDKs are all trying to determine how to interpret the PQC algorithm standards from NIST and it appears many are still working from various test identifiers rather than the official identifiers which will make the crypto environment challenging for a time and will certainly have some implications for interoperability.

#### KMIP 3.0 Usage Guide
- Judy F is continuing to work through changes to the 3.0 Specification and when 3.0 Profiles/Test Cases is stable and will work through these.

### New Business
- Public Review: 
  - The current version which has been circulated for public review may need to be updated as the material for Post-Quantum Cryptographic (PQC) algorithms became available after the current draft was prepared.   
  - This also leads up to the question of should we update the document to the current OASIS template as TCAdmin has some document format conversion issues with the old template as they prepared the documents for the public review.
  - Generally agreed that we may have to obtain the latest templates and apply this to the next version of the Specification and associated documents.
  - Any new version will be for the PQC material and as it will be additions and not updates to the previous material it is possible that we will not require public review to the old material.
  - Also noted that to date we have not received any comments from the current public review or if there are they have not yet been passed through.

### Next Meeting
- Next TC Meeting: October 31, 2024

### Call for Additional Attendees (Greg)
- Tony Cox
- Bruce Rich

### Motion to Adjourn
- Tim H moves and Tim C seconds, No objections, abstentions, or comments. Meeting adjourned.

### Meeting Adjourned at 17:38 US-EST

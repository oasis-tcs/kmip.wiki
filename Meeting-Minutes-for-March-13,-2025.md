### Meeting commenced 17:02 PM US-EST

#### Attendance
|  Name | Organization |
| --- | --- |
|Bartell, Jeff |Individual |
|Chevalier, Tim |NetApp |
|Cox, Tony |TC Logic |
|Furlong, Judith |Dell |
|Gaikwad, Deepak |Dell |
|Hudson, Tim |Cryptsoft |
|Marshall, Scott |Cryptsoft |
|Rich, Bruce |Cryptsoft |
|Scott, Greg |Cryptsoft |

- 9 of 9 Eligible Attendees
- 100%
- Quorum Achieved

### Proposed Agenda
- Roll Call
- Review/Approve Agenda
- Approve Minutes (February 27, 2025)
- Interop PQC
- Review of KMIP 3.0 Work List
- KMIP 3.0 Status Updates
  - KMIP 3.0 Profiles/Test Cases
  - KMIP 3.0 Specification
  - KMIP 3.0 Usage Guide
- New Business
- Next Meeting (March 27, 2025)
- Call for Additional Attendees
- Adjourn Meeting

### Motion to approve Agenda
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Agenda approved.

### Motion to approve previous meeting minutes from February 27, 2025
- Tim C moves, Tim H seconds. No objections, abstentions, or comments. Minutes for the February 27, 2025 meeting are approved.

### Interop PQC
- Tim H gave an update on the successful PQC Interop between between Cryptsoft, NetApp and P6R that covered all the post-quantum algorithms and the full set of test cases for them.
- Results of the interop can be found at [2025 PQC Interop Results](https://kmip-interop.org/).
- The site has links to the details of the test cases and references to the TC documents.
- [KMIP TC PQC Interoperability Test Process](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72606) describes how the interop was conducted.
- [2025 PQC Interop background](https://kmip-interop.org/background.html) provides additional information about the interop.
- Cryptsoft, NetApp, and P6R posted statements of use against the working drafts and have committed to redo them against the committee specs.
  - [Cryptsoft SOU](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72638)
  - [NetApp SOU](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72641)
  - [P6R SOU](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72640)
   
### Review of KMIP 3.0 Work List
- Greg reviewed the [KMIP 3.0 Work List](https://github.com/oasis-tcs/kmip/wiki/KMIP-3.0).
- For Current Proposals:
  - Split key references is done per Tim H.
  - NIST PQC Identifiers were done in the latest update.
- For Pending Proposals:
  - Other System Objects - deferred to 3.1 per Tim H.
  - LMS and XMSS Signatures - Tim H will work on the proposals. If they are not finished in the next two weeks, they will be deferred to 3.1.
  - Hash then Sign - Some discussion re this in the meeting, noted that this was a question but now being handled in work around integrating the different PQC algorithms. 

https://github.com/cryptsoft/tjh/blob/main/ml-dsa-external-mu.md

### KMIP 3.0 Status Update
#### KMIP 3.0 Profiles/Test Cases
- Tim H is working on update to list the new PQC test cases.
- The profiles have already been updated for PQC.

#### KMIP 3.0 Specification
- There were no updates on the spec.

#### KMIP 3.0 Usage Guide
- Tim H is working on usage guide material for Judy.

### New Business
#### Using GitHub Issues and Projects
- PKCS#11 is going to trial GitHub Issues and Projects based on how OpenSSL is using them for project management. 
  - Example of an OpenSSL project - https://github.com/orgs/openssl/projects/20/views/13
- Tim H said that he would work with the co-chairs on a propopsal for how the KMIP TC could use them to replace the current wiki page used for project management.

#### ICMC
- Tony C will be incorporating the Interop PQC results and statements of use into his presentation at ICMC.

### Next Meeting
- Next TC Meeting: March 27, 2025

### Call for Additional Attendees (Greg)
- None

### Motion to Adjourn
- Tim H moves and Tim C seconds, No objections, abstentions, or comments. Meeting adjourned.

### Meeting Adjourned at 17:29 US-EST

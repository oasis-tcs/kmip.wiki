## Meeting Minutes March 27, 2025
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
- Approve Minutes (March 13, 2025)
- Review of KMIP 3.0 Work List
- KMIP 3.0 Status Updates
  - KMIP 3.0 Profiles/Test Cases
  - KMIP 3.0 Specification
  - KMIP 3.0 Usage Guide
- New Business
- Next Meeting (April 10, 2025)
- Call for Additional Attendees
- Adjourn Meeting

### Motion to approve Agenda
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Agenda approved.

### Motion to approve previous meeting minutes from March 13, 2025
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Minutes for the March 13, 2025 meeting are approved.

### Review of KMIP 3.0 Work List
- [KMIP 3.0 Work List](https://github.com/oasis-tcs/kmip/wiki/KMIP-3.0) was reviewed. 
- Greg went through all the approved proposals and matched them up to a document and the meeting in which they were approved.
- LMS and XMSS Signatures will be deferred to KMIP 3.1 per Tim H. Tim C and Greg agree.
- Hash then Sign can be dropped per Judy as this is being addressed as part of each post quantum algorithm implementation.
- Greg will move LMS and XMSS Signatures and Other System Objects to [KMIP 3.1 Work List](https://github.com/oasis-tcs/kmip/wiki/KMIP-3.1)
- The outstanding public comments on the KMIP Spec were discussed:
  - Cryptographic usage mask after key revocation
    - During the discussion, it was determined that this was addressed in the KMIP Spec when the question was asked, but a response to the comment was not sent. 
 Email response was prepared and sent during the meeting.
	- The comment and response can be found here: [cryptographic usage mask after key revocation](https://groups.oasis-open.org/communities/community-home/digestviewer/viewthread?GroupId=4675&MessageKey=7fddced0-fe69-4fce-9a83-e313b8bc3d7a&CommunityKey=2b5e5c66-cc41-4aa5-92ee-018f5aa7dfc4)
  - Alternative/Alternate failover endpoints naming
    - In the discussion, it was decided that "Alternate Failover Endpoints" is the correct name and will be corrected in KMIP 3.0.
    - The comment and response can be found here: [Alternative/Alternate failover endpoints naming](https://groups.oasis-open.org/communities/community-home/digestviewer/viewthread?GroupId=4675&MessageKey=412f9d49-99d1-490e-8be1-a28b1db233ff&CommunityKey=2b5e5c66-cc41-4aa5-92ee-018f5aa7dfc4)

### KMIP 3.0 Status Update
#### KMIP 3.0 Profiles/Test Cases
- There were no updates for the profiles and test cases.

#### KMIP 3.0 Specification
Greg uploaded the KMIP Spec V3.0 WD20 Markup to the OASIS documents prior to the meeting which changed the Split Key reference to the SAM TC Specification.

### Motion to approve [KMIP Spec v3.0 WD20](https://groups.oasis-open.org/higherlogic/ws/public/document?document_id=72684&wg_id=39d0c648-0a66-4f46-b343-018dc7d3f19c).
- Tim H moves, Greg and Tony C seconds. No objections, abstentions, or comments. Motion approved.

#### KMIP 3.0 Usage Guide
- Judy is waiting for the proposal submitters to send in their usage guide updates.
- Tim H will go through the proposals from people no longer in the TC and write any necessary usage guide material.
- Tim H and Judy discussed what level of Usage Guide text for PQC should be included. It was decided to introduce PQC and its concepts and reference NIST and other relevant sites for further information.

### New Business
- None

### Next Meeting
- The April 10 meeting is cancelled due to ICMC.
- The April 24 meeting is cancelled due to an Australian holiday.
- Next TC Meeting: May 8, 2025

### Call for Additional Attendees (Greg)
- Deepak Gaikwad (Dell)

### Motion to Adjourn
- Tim H moves and Tim C seconds, No objections, abstentions, or comments. Meeting adjourned.

### Meeting Adjourned at 17:45 US-EST
### Meeting commenced 17:00 PM US-EST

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

- 9 of 11 Eligible Attendees
- 82%
- Quorum Achieved

### Proposed Agenda
- Roll Call
- Approve Agenda
- Review/Approve Minutes (January 16, 2025)
- Interop Summary 
- KMIP 3.0 Status Updates
  - KMIP 3.0 Profiles/Test Cases
  - KMIP 3.0 Specification
  - KMIP 3.0 Usage Guide
- New Business
  - Proposed changes to the templates for OASIS standards
  - OASIS GitHub Wiki
- Next Meeting
- Call for Additional Attendees
- Adjourn Meeting

### Motion to approve Agenda
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Agenda approved.

### Motion to approve previous meeting minutes from January 16, 2025
- Tim C moves, Bruce seconds. No objections, abstentions, or comments. Minutes for the January 16, 2025 meeting are approved.

### KMIP 3.0 Status Update
#### KMIP 3.0 Profiles/Test Cases
- IETF has not yet settled on a private key format for ML-KEM and ML-DSA.
- Tim H is working on updating the non-PKCS #8 test cases with both seed and private key formats.
- The PKCS #8 test cases will need to be updated when IETF comes to a decision. 

#### KMIP 3.0 Specification
- Tim H posted [KMIP Spec v3.0 WD18](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72473)
  - It did not include the tag value for Seed, which will need to be added.
- It was discussed from a KMIP perspective whether or not to wait for IETF to come to a decision before finalizing and releasing KMIP 3.0.
- At the next meeting, the 3.0 list will be reviewed to identify the work needed to close out 3.0.
- Greg will work on updating the links to the latest specification and working draft and the profiles.
- Tim H will send out example test cases for FIPS 205 SLH-DSA and an example test case for seed and private key format types.

#### KMIP 3.0 Usage Guide
- There were no usage guide updates.

### New Business
#### Proposed changes to the templates for OASIS standards
- OASIS has made some proposed revisions to the official templates for Committee Specification Drafts, Committee Specifications, and OASIS Standards.
- Judy has reviewed the changes. The major changes are the movement of normative and non-normative references to appendices instead of the front of the document and to streamline conversions to other document formats.
- The comment period runs through February 28.
- It is unknown if the KMIP 3.0 documents will be grandfathered into the old templates or if they will need to be converted again.
- Judy will forward the email about the proposed revisions to the TC.

#### OASIS GitHub Wiki
- All the content on the old wiki has been moved to the new KMIP TC GitHub wiki.
- The meeting minutes are still being worked on to clean up formatting and updating links to the new markdown format.
- Links in the meeting minutes have been updated and verified going back through 2019 to ensure that they work. This covers finalizing KMIP 2.1 and the planning and work on KMIP 3.0.
  - Where there is a link in the motion, the actual words of the motion, including the link, have been maintained. The link has been changed to a label that points to the actual link of the document.
  - There are no current plans to verify the links in meeting minutes prior to 2019.
- There are meeting minutes in the document registry from before 2013. The old wiki only had minutes back through 2013. Greg does not see the value of bringing them into the GitHub wiki.
- The minutes downloaded from the old wiki have been placed in the KMIP TC GitHub repo - https://github.com/oasis-tcs/kmip/tree/master/historical_tc_records/wiki_meeting_minutes
- Judy would like to thank Greg and Jeff for their work on this effort. Tim C echoes the thanks.

### Next Meeting
- Next TC Meeting: February 27, 2025

### Call for Additional Attendees (Greg)
- None

### Motion to Adjourn
- Tim H moves and Tim C seconds, No objections, abstentions, or comments. Meeting adjourned.

### Meeting Adjourned at 17:28 US-EST
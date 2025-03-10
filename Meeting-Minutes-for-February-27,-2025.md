### Meeting commenced 17:00 PM US-EST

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
- Review/Approve Agenda
- Approve Minutes (February 13, 2025)
- KMIP 3.0 Status Updates
  - KMIP 3.0 Profiles/Test Cases
  - KMIP 3.0 Specification
  - KMIP 3.0 Usage Guide
- Proposed changes to the templates for OASIS standards
- New Business
- Next Meeting
- Call for Additional Attendees
- Adjourn Meeting

### Motion to approve Agenda
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Agenda approved.

### Motion to approve previous meeting minutes from February 13, 2025
- Tim C moves, Tim H seconds. No objections, abstentions, or comments. Minutes for the February 13, 2025 meeting are approved.

### KMIP 3.0 Status Update
#### KMIP 3.0 Profiles/Test Cases
- Tim H posted two revisions of the [KMIP 3.0 PQC Test Cases](https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72593)
- This update included test cases for ML-KEM, ML-DSA and SHL-DSA using ACVP test vendors
- The second revision fixed a case sensitivity issue and added a missing value 
- Tim H thanked Bruce R (CryptSoft) and Mark J (P6R) for all the feedback they provided on these test cases


- An interop exercise will be run between NetApp, PC6R and CryptoSoft for these new PQC test cases within the next two weeks.  
- Assuming the interop testing is successful these three vendors have agreed to provide Statements of Use (SOUs) covering that include these PQC tests.
- Tony C asked about the process that would be followed for the interop.   He recommended that the process be documented and posted to the TC site.  This way he could reference it in his KMIP presentation at ICMC 2025.
- Tim H agreed to pull together a document outlining the interop process

#### KMIP 3.0 Specification
- Tim H posted [KMIP Spec v3.0 WD19]( https://groups.oasis-open.org/higherlogic/ws/groups/39d0c648-0a66-4f46-b343-018dc7d3f19c/documents/drafts2245/document?document_id=72579)
- This version adds the tag value for Seed that was missing in WD18
- This version also adds additional tags required for algorithm testing so its possible to pass the FIPS 140ACVP tests for ML-KEM, ML-DSA and SLH-DSA via KMIP

- Tim C asked whether the input byte string referred to Seed or Expanded Key.  Tim H replied that seed should be passed in the Create Key Pair (section 6.1.11) (Change is not redlined in latest update since it was added in prior release).

- Review of the KMIP 3.0 work list was deferred until the next TC meeting since Greg is still working on updating the links to the latest specification and working draft and the profiles.  Greg expects to complete this early next week

#### KMIP 3.0 Usage Guide
- There were no usage guide updates.

### Proposed changes to the templates for OASIS standards
- Continued discussion from prior meeting on the new templates for Committee Specification Drafts, Committee Specifications, and OASIS Standards.
- Greg and Tim H both indicated that they had reviewed the new templates and felt the changes seemed to be harmless. They felt the existing KMIP 3.0 documents could be converted to the new format relatively easily OASIS requires.

### New Business
- None

### Next Meeting
- Next TC Meeting: March 13, 2025

### Call for Additional Attendees (Greg)
- Tony Cox (TC Logic)

### Motion to Adjourn
- Tim H moves and Tim C seconds, No objections, abstentions, or comments. Meeting adjourned.

### Meeting Adjourned at 17:20 US-EST
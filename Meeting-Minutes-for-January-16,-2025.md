## Meeting Minutes January 16, 2025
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
- Review/Approve Minutes (December 12, 2024)
- Interop Summary 
- KMIP 3.0 Status Updates
  - KMIP 3.0 Profiles/Test Cases
  - KMIP 3.0 Specification
  - KMIP 3.0 Usage Guide
- New Business
  - OASIS Marketing Events 
- Next Meeting
- Call for Additional Attendees
- Adjourn Meeting

### Motion to approve Agenda
- Tim H moves, Tim C seconds. No objections, abstentions, or comments. Agenda approved.

### Motion to approve previous meeting minutes from December 12, 2024 
- Tim C moves, Judy seconds. No objections, abstentions, or comments. Minutes for the December 12, 2024 meeting are approved.

### Interop summary
- The Interop summary graphs on the [KMIP Wikipedia page](https://en.wikipedia.org/wiki/Key_Management_Interoperability_Protocol) have been updated to show client and server vendors who did more than two Interops.
- The [old KMIP wiki](https://wiki.oasis-open.org/kmip) has been updated as follows:
  - A message has been added to the main page of the wiki that the old wiki is currently being migrated over to the [KMIP GitHub Wiki](https://github.com/oasis-tcs/kmip/wiki).
  - The Known Implementations link on the main page has been updated to point to page on the KMIP GitHub Wiki.
  - The Known Implementations page has been updated to say that the page is now being updated on the KMIP GitHub Wiki along with a new link to the page.

### KMIP 3.0 Status Update
#### KMIP 3.0 Profiles/Test Cases
- Tim H is working on updates to the test cases.
- Tim H discussed updates from IETF around how to represent and distribute ML-DSA and ML-KEM key material. IETF current position is to just pass the seed vs the key. There are concerns from the SDK vendor community who see the need to support both seed and key variations. We are waiting to see how this discussion unfolds.
- The OASIS PKCS#11 TC has chosen to support both the seed and key variants.
- Bruce brought up running a mini Interop once that has been figured out. Tim H agreed in having a post quantum focused KMIP Interop if there are enough vendors.
- If there are vendors willing to participate in such an Interop, let the TC or Tim H know.

#### KMIP 3.0 Specification
- Greg has been working on the updated to the KMIP GitHub wiki and is waiting for the updated profiles and test cases.

#### KMIP 3.0 Usage Guide
- Judy is waiting for the updated spec.

### New Business
#### GitHub update
- An initial set of TC members were given access to the [repo](https://github.com/oasis-tcs/kmip). If you would like to get access, send Judy your GitHub account.
- Greg has brought across the tables from the 3.0 and 3.1 pages on the old wiki to the new KMIP GitHub wiki
- Jeff is working on bringing over the minutes from the old wiki into the KMIP GitHub wiki.

#### OASIS Marketing Events 
- Greg posted an email to the list from Jane Harnad about planning marketing and event opportunities for 2025. 
- Tony C said that his proposal for KMIP at ICMC in April has been accepted. It will be on the value of multi-vendor interoperability testing and its importance on having solid PQC implementations.
- Tony C will reach out to Jane about ICMC.
- Judy brought up the possibility of a face to face and if there is an event to sync it with. Tim brought up the OpenSSL conference in October in Prague as a possibility and offered to organize space to host the TC if there was interest in attending.

### Next Meeting
- The January 30 meeting is cancelled
- Next TC Meeting: February 13, 2025

### Call for Additional Attendees (Greg)
- Tony C

### Motion to Adjourn
- Tim H moves and Tim C seconds, No objections, abstentions, or comments. Meeting adjourned.

### Meeting Adjourned at 17:40 US-EST
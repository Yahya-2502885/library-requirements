\# Software Requirements Specification (SRS)

\## Online Library System



\## 1. Version History



| Version | Date | Author | Approver | Change |

|---|---|---|---|---|

| 0.1 | 07-Dec-2026 | Yahya Anjum | | Initial draft of 13 requirements |



\## 2. Project Overview



The Online Library System will help members search and borrow books, manage returns and reservations, and help librarians manage library records.



\## 3. Requirements



| ID | Requirement | MoSCoW | Source | Acceptance Criteria | Status |

|---|---|---|---|---|---|

| REQ-001 | The system shall allow visitors to register using their name, member ID and email. | Must | Librarian interview | Duplicate member IDs are rejected and a confirmation email is sent. | Approved |

| REQ-002 | The system shall allow registered members to log in using email and password. | Must | Student survey | After 3 failed attempts, the account is locked for 15 minutes. | Approved |

| REQ-003 | The system shall allow members to search books by title, author or ISBN. | Must | Student survey | Partial titles return matching books; no matches display "No results found". | Approved |

| REQ-004 | The system shall allow members to borrow up to 5 books at a time. | Must | Librarian interview | A sixth book cannot be borrowed and a message is displayed. | Approved |

| REQ-005 | The system shall allow librarians to record book returns and mark books as available. | Must | Issue-desk observation | Returned books appear as Available in search results. | Approved |

| REQ-006 | The system shall set a loan period of 14 days and display the due date. | Must | Library policy document | The due date is 14 days after borrowing and appears in the confirmation. | Approved |

| REQ-007 | The system shall charge Rs. 20 per overdue day after a 3-day grace period. | Should | Workshop | Fine = Rs. 20 × days overdue beyond the grace period. | Approved |

| REQ-008 | The system shall email members a reminder 2 days before the due date. | Should | Student survey | A reminder email is sent 48 hours before the due date. | Approved |

| REQ-009 | The system shall allow members to reserve books that are currently on loan. | Should | Student survey | Members are notified when the book is returned and it is held for 2 days. | Approved |

| REQ-010 | The system shall allow librarians to add, edit and remove catalogue records. | Must | Librarian interview | New records appear in search results after saving. | Approved |

| REQ-011 | The system shall display search results within 3 seconds for 95% of queries on a catalogue of up to 50,000 records. | Should | Workshop with IT team | Load testing confirms 95% of queries complete within 3 seconds. | Approved |

| REQ-012 | The system shall suggest up to 5 books based on a member's borrowing history. | Could | Workshop | Suggestions exclude books the member has already borrowed. | Approved |

| REQ-013 | The system shall provide a native mobile application. | Won't | Student survey | Deferred to a future release. | Deferred |



\## 4. Notes



\- Must requirements are essential for the current release.

\- Should requirements are important but not essential.

\- Could requirements are optional.

\- Won't requirements are excluded from the current release.


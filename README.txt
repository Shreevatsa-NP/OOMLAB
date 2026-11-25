OOM LAB - files separated by diagram type
=========================================
Systems: Hotel Management, Credit Card Processing, Library Management,
         Stock Maintenance, Passport Automation

File types
  .uml = StarUML 5.0.2 format     .mdj = newer StarUML (JSON) format
  Open each file in the matching StarUML version.

1_Use_Case   Hotel, Credit Card, Library, Stock, Passport (.uml, split from use_case_h.uml)
             Hotel_Management_UseCase_2.mdj = a second Hotel use case diagram
             (it was inside "Credit Card Sequence.mdj").
2_Class      All 5 systems as .uml; Library, Stock, Passport also as .mdj (separate drawings).
3_Sequence   Hotel, Credit Card, Library, Stock, Passport.
             Stock has both .uml and .mdj versions.
4_Activity   Hotel, Credit Card.
5_State      Hotel, Credit Card, Library, Passport, Stock.

Notes
- Every file holds one diagram type. The empty default "Main" diagram that
  StarUML creates in every project was left in place.
- "OOM SQS4 (1).uml" was byte-identical to "OOM SQS2 (1).uml", so only one copy
  is included (Stock_Maintenance_Sequence.uml).
- "Library Management State.mdj" also had an empty activity diagram; it was removed.
- Missing from the source: Activity for Library, Stock, Passport.

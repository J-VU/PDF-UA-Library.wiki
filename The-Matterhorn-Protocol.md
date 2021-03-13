## What is it?
"Intended for software developers and document testers, the Matterhorn Protocol is designed to foster PDF/UA adoption by specifying a common set of tests to facilitate the exchange of detailed information on PDF/UA conformance."

A PDF is available from [this page](https://www.pdfa.org/resource/the-matterhorn-protocol-1-02/) at the [PDF Association](https://www.pdfa.org/) website.

In short, it consists of 31 Checkpoints comprised of 136 Failure Conditions. Of those, 87 failure conditions can be determined by software alone, 47 failure conditions usually require human judgment, and 2 failure conditions have no specific tests (as of the document's publishing in 2014).

### Checkpoints
#### Checkpoint 01: Real content tagged
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     01-001     |     Artifact is tagged as real content.     |     UA1:7.1-1     |     Object     |     Human     |     -     |
|     01-002     |     Real content is marked as artifact.     |     UA1:7.1-1     |     Object     |     Human     |     -     |
|     01-003     |     Content marked as Artifact is present inside tagged   content.     |     UA1:7.1-1     |     Object     |     Machine     |     -     |
|     01-004     |     Tagged content is present inside content marked as   Artifact.     |     UA1:7.1-1     |     Object     |     Machine     |     -     |
|     01-005     |     Content is neither marked as Artifact nor tagged as   real content.     |     UA1:7.1-2     |     Object     |     Machine     |     -     |
|     01-006     |     The structure type and attributes of a structure element are not semantically appropriate for the   structure element. All of the following structure types must be taken into   account:            Document, Part, Art, Sect, Div, BlockQuote, Caption,      TOC, TOCI, Index, NonStruct, Private, P, H, H1, H2, H3,        H4, H5, H6, L, LI, Lbl, LBody, Table, TR, TH, TD,   THead,      TBody, TFoot, Span, Quote, Note, Reference, BibEntry,   Code, Link, Annot, Ruby, Warichu, RB, RT, RP, WT, WP, Figure, Formula, Form.            NOTE 1: Structure type is not semantically appropriate if   the nature of the content inside the structure element does not match the   structure type of the structure element.               NOTE 2: For any non-standard structure types, the standard   structure type to which the type is rolemapped shall be used for validation.            NOTE 3: Tables are regular when the number of logical   cells is equal in each row after accounting for rowspan and colspan   attributes.            While PDF/UA-1 does not prohibit irregular tables,   irregular tables are almost always a strong indicator of improper table   structure. It may be a good idea to raise a warning when such tables are   encountered, but it is not required by the Matterhorn Protocol.            NOTE 4: The value of table cell attributes is a   function of the cell’s semantic role in the table’s structure. Therefore, a   TH cell may not include a Scope attribute with an inappropriate value.     |     UA1:7.1-2     |     Object     |     Human     |     -     |
|     01-007     |     Suspect entry has a value of true.     |     UA1:7.1-11     |     Doc     |     Machine     |     -     |

#### Checkpoint 02: Role Mapping
|     Index     |     Failure Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     02-001     |     One or more non-standard tag’s mapping does not terminate   with a standard type.            NOTE: Although PDF/UA defines the nomenclature for heading   levels above H6 (Hn), these are not standard structure types (as defined in   ISO 32000-1) and therefore Hn tags must (PDF/UA-1 7.1, paragraph 1) be   rolemapped to a standard structure type. According to PDF/UA-1,   PDF/UA-conforming processors are expected to ignore such mappings and respect   the heading level.     |     UA1:7.1-3     |     Doc     |     Machine     |     -     |
|     02-002     |     The mapping of one or more non-standard types is   semantically inappropriate.     |     UA1:7.1-3     |     Doc     |     Human     |     -     |
|     02-003     |     A circular mapping exists.     |     UA1:7.1-3     |     Doc     |     Machine     |     -     |
|     02-004     |     One or more standard types are remapped.     |     UA1:7.1-4     |     Doc     |     Machine     |     -     |

#### Checkpoint 03: Flickering
(Note these are all Human)
|     Index     |     Failure Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     03-001     |     One or more Actions lead to flickering.     |     UA1:7.1-5     |     Page     |     Human     |     -     |
|     03-002     |     One or more multimedia objects contain flickering content.     |     UA1:7.1-5     |     Object     |     Human     |     -     |
|     03-003     |     One or more JavaScript actions lead to flickering.     |     UA1:7.1-5     |     JS     |     Human     |     -     |
 
#### Checkpoint 04: Color and Contrast
(Note: This is only Human - though color contrast is something that can be checked on a web page...)
|     Index     |     Failure Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     04-001     |     Information is conveyed by contrast, color, format or   layout, or some combination thereof but the content is not tagged to reflect   all meaning conveyed by the use of contrast, color, format or layout, or some   combination thereof.     |     UA1:7.1-6     |     Object     |     Human     |     -     |

#### Checkpoint 05: Sound
(Note: These are all Human)
|     Index     |     Failure Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     05-001     |     Media annotation present, but audio content not available in   another form.            NOTE 1: An example of another form is a transcript.     |     UA1:7.1-7     |     Object     |     Human     |     -     |
|     05-002     |     Audio annotation present, but content not available in   another form.            NOTE 2: An example of another form is a transcript.     |     UA1:7.1-7     |     Object     |     Human     |     -     |
|     05-003     |     JavaScript uses beep function but does not provide another   means of notification.     |     UA1:7.1-7     |     JS     |     Human     |     -     |

#### Checkpoint 06: Metadata
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     06-001     |     Document does not contain XMP metadata stream     |     UA1:7.1-8     |     Doc     |     Machine     |     -     |
|     06-002     |     The metadata stream in the Catalog dictionary does not   include the PDF/UA identifier.     |     UA1:5     |     Doc     |     Machine     |     -     |
|     06-003     |     Metadata stream does not contain dc:title     |     UA1:7.1-8     |     Doc     |     Machine     |     -     |
|     06-004     |     dc:title does not clearly identify the document     |     UA1:7.1-8     |     Doc     |     Human     |     -     |

#### Checkpoint 07: Dictionary
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     07-001     |     ViewerPreferences dictionary of the Catalog dictionary   does not contain DisplayDocTitle key.     |     UA1:7.1-9     |     Doc     |     Machine     |     -     |
|     07-002     |     ViewerPreferences dictionary of the Catalog dictionary   contains DisplayDocTitle key with a value of false.     |     UA1:7.1-9     |     Doc     |     Machine     |     -     |

#### Checkpoint 08: OCR Validation
(Note: These are all Human)
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     08-001     |     OCR-generated text contains significant errors.     |     UA1:7.1-10     |     Page     |     Human     |     -     |
|     08-002     |     OCR-generated text is not tagged      |     UA1:7.1-10     |     Page     |     Human     |     01-006     |

#### Checkpoint 09: Appropriate Tags
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     09-001     |     Tags are not in logical reading order.     |     UA1:7.2-1     |     Doc     |     Human     |     -     |
|     09-002     |     Structure elements are nested in a semantically   inappropriate manner. (e.g., a table inside a heading).     |     UA1:7.2-1     |     Object     |     Human     |     -     |
|     09-003     |     The structure type (after applying any role-mapping as   necessary) of a structure element is not semantically   appropriate.     |     UA1:7.2-1     |     Object     |     Human     |     01-006     |
|     09-004     |     A table-related structure element is used in a way that   does not conform to the syntax defined in ISO 32000-1, Table 337.     |     UA1:7.2-1     |     Object     |     Machine     |     -     |
|     09-005     |     A list-related structure element is used in a way that   does not conform to Table 336 in ISO 32000-1.     |     UA1:7.2-1     |     Object     |     Machine     |     -     |
|     09-006     |     A TOC-related structure element is used in a way that   does not conform to Table 333 in ISO 32000-1.     |     UA1:7.2-1     |     Object     |     Machine     |     -     |
|     09-007     |     A Ruby-related structure element is used in a way that   does not conform to Table 338 in ISO 32000-1.     |     UA1:7.2-1     |     Object     |     Machine     |     -     |
|     09-008     |     A Warichu-related structure element is used in a way   that does not conform to Table 338 in ISO 32000-1.     |     UA1:7.2-1     |     Object     |     Machine     |     -     |

#### Checkpoint 10: Character Mappings
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     10-001     |     Character code cannot be mapped to Unicode.     |     UA1:7.2-2     |     Object     |     Machine     |     -     |

#### Checkpoint 11: Declared Natural Language
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     11-001     |     Natural language for text in page content cannot be   determined.      |     UA1:7.2-3     |     Object     |     Machine     |     -     |
|     11-002     |     Natural language for text in “Alt”, “ActualText” and   “E” attributes cannot be determined.     |     UA1:7.2-3     |     Object     |     Machine     |     -     |
|     11-003     |     Natural language in the Outline entries cannot be   determined.     |     UA1:7.2-3     |     Object     |     Machine     |     -     |
|     11-004     |     Natural language in the “Contents” entry for   annotations cannot be determined.     |     UA1:7.2-3     |     Object     |     Machine     |     -     |
|     11-005     |     Natural language in the TU key for form fields cannot   be determined.     |     UA1:7.2-3     |     Object     |     Machine     |     -     |
|     11-006     |     Natural language for document metadata cannot be   determined.     |     UA1:7.2-3     |     Doc     |     Machine     |     -     |
|     11-007     |     Natural language is not appropriate.     |     UA1:7.2-3     |     All     |     Human     |     -     |

#### Checkpoint 12: Stretchable Characters
(Note: Human Only)
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     12-001     |     Stretched characters are not represented appropriately.       |     UA1:7.2-4     |     Object     |     Human     |     -     |

#### Checkpoint 13: Graphics
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     13-001     |     Graphics objects other than text objects and artifacts   are not tagged with a Figure tag.     |     UA1:7.3-1     |     Object     |     Human     |     -     |
|     13-002     |     A link with a meaningful background does not include   alternative text describing both the link and the graphic’s purpose.     |     UA1:7.3-1     |     Object     |     Human     |     -     |
|     13-003     |     A caption is not tagged with a Caption tag.      |     UA1:7.3-2     |     Object     |     Human     |     -     |
|     13-004     |     Figure tag alternative or replacement text missing.     |     UA1:7.3-3     |     Object     |     Machine     |     -     |
|     13-005     |     Actual text used for a Figure for which Alternative   text is more appropriate.     |     UA1:7.3-4     |     Object     |     Human     |     -     |
|     13-006     |     Graphics objects that possess semantic value only   within a group of graphics objects is tagged on its own.     |     UA1:7.3-5     |     Object     |     Human     |     -     |
|     13-007     |     A more accessible representation is not used.     |     UA1:7.3-6     |     Object     |     Human     |     -     |

#### Checkpoint 14: Headings
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     14-001     |     Headings are not tagged.     |     UA1:7.4-1     |     Doc     |     Human     |     01-006     |
|     14-002     |     Does use numbered headings, but the first heading tag   is not H1.     |     UA1:7.4.2-1     |     Doc     |     Machine     |     -     |
|     14-003     |     Numbered heading levels in descending sequence are   skipped (Example: H3 follows directly after H1).     |     UA1:7.4-1     |     Doc     |     Machine     |     -     |
|     14-004     |     Numbered heading tags do not use Arabic numerals.     |     UA1:7.4.3-1     |     Object     |     Human     |     01-006     |
|     14-005     |     Content representing a 7th level (or higher)   heading does not use an “H7” (or higher) tag.        |     UA1:7.4.3-1     |     Object     |     Human     |     01-006     |
|     14-006     |     A node contains more than one H tag.     |     UA1:7.4.4-1     |     Object     |     Machine     |     -     |
|     14-007     |     Document uses both H and H# tags.            NOTE: In weakly-structured documents, headings always   take the form “Hn” (e.g., H1, H2, Hn) without intervening whitespace or   numerical separators.     |     UA1:7.4.4-3     |     Doc     |     Machine     |     -     |

#### Checkpoint 15: Tables
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     15-001     |     A row has a header cell, but that header cell is not   tagged as a header.     |     UA1:7.5-1     |     Object     |     Human     |     -     |
|     15-002     |     A column has a header cell, but that header cell is not tagged as a header.     |     UA1:7.5-1     |     Object     |     Human     |     -     |
|     15-003     |     In a table not organized with Headers attributes and IDs, a TH cell does not contain a Scope attribute.      |     UA1:7.5-2     |     Object     |     Machine     |     -     |
|     15-004     |     Content   is tagged as a table for information that is not organized in rows and columns.     |     UA1:7.5-3     |     Object     |     Human     |     -     |
|     15-005     |     A given cell’s header cannot be unambiguously determined.     |     UA1:7.5-2     |     Object     |     Human     |     01-006     |

#### Checkpoint 16: Lists
(Note: These are all Human)
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     16-001     |     List is an ordered list, but no value for the   ListNumbering attribute is present.     |     UA1:7.6-1     |     Object     |     Human     |     -     |
|     16-002     |     List is an ordered list, but the ListNumbering value is   not one of the following: Decimal, UpperRoman, LowerRoman, UpperAlpha,   LowerAlpha.     |     UA1:7.6-1     |     Object     |     Human     |     -     |
|     16-003     |     Content is a list but is not tagged as a list.     |     UA1:7.6-2     |     Object     |     Human     |     01-006     |

#### Checkpoint 17: Mathematical Expressions
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     17-001     |     Content is a mathematical expression but is not tagged   with a Formula tag.     |     UA1:7.7-1     |     Object     |     Human     |     01-006     |
|     17-002     |     Formula tag is missing an Alt attribute.     |     UA1:7.7-1     |     Object     |     Machine     |     -     |
|     17-003     |     Unicode mapping requirements are not met.     |     UA1:7.7-2     |     Object     |     Machine     |     10-001     |

#### Checkpoint 18: Page Headers and Footers
(Note: These are both Human)
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     18-001     |     Headers and footers are not marked as pagination   artifacts.     |     UA1:7.8-1     |     Object     |     Human     |     -     |
|     18-002     |     Header or footer artifacts are not classified as Header   or Footer subtypes.     |     UA1:7.8-1     |     Object     |     Human     |     -     |

#### Checkpoint 19: Notes and References
|     Index     |     Failure   Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     19-001     |     Footnotes, endnotes, note labels are not tagged as   Note.     |     UA1:7.9-1     |     Object     |     Human     |     -     |
|     19-002     |     References are not tagged as Reference.     |     UA1:7.9-1     |     Object     |     Human     |     -     |
|     19-003     |     ID key of the Note tag is not present.     |     UA1:7.9-2     |     Object     |     Machine     |     -     |
|     19-004     |     ID key of the Note tag is non-unique.     |     UA1:7.9-2     |     Object     |     Machine     |     -     |

#### Checkpoint 20: Optional Content
|     Index     |     Failure Condition     |     Section     |     Type     |     How     |     See     |
|-|-|-|-|-|-|
|     20-001     |     Name entry is missing or has an empty string as its value in   an Optional Content Configuration      Dictionary in the Configs entry in the OCProperties entry   in the Catalog dictionary.      |     UA1:7.10-1     |     Object     |     Machine     |     -     |
|     20-002     |     Name entry is missing or has an empty string as its value   in an Optional Content Configuration Dictionary that is the value of the D   entry in the OCProperties entry in the Catalog dictionary.     |     UA1:7.10-1     |     Object     |     Machine     |     -     |
|     20-003     |     The AS key appears in an Optional Content Configuration   Dictionary.     |     UA1:7.10-2     |     Object     |     Machine     |     -     |

#### Checkpoint 21: Embedded Files
#### Checkpoint 22: Article Threads
#### Checkpoint 23: Digital Signatures
#### Checkpoint 24: Non-Interactive Forms
#### Checkpoint 25: XFA
#### Checkpoint 26: Security
#### Checkpoint 27: Navigation
#### Checkpoint 28: Annotations
#### Checkpoint 29: Actions
#### Checkpoint 30: XObjects
#### Checkpoint 31: Fonts 


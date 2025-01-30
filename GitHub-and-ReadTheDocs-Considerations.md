There have been a number of different suggestions and preferences expressed with respect to the setup of the MusicBrainz documentation on GitHub and ReadTheDocs.  All have their potential benefits, however not all are mutually compatible.  This review is intended to provide additional analysis and a clear means of evaluating the various options available, so that the "correct" (i.e. best compromise) option can be agreed upon to move forward.

Research of each of the options has been done by @wileyfoxyx, and analysis of the information and recommendations has been done by @wileyfoxyx and @rdswift jointly.


## Assumptions and Constraints

The following are the assumptions and constrants upon which the analysis is based:

* [Confirmed] The documentation will be developed using Sphinx, and individual pages can be provided in either restructuredtext (reST) or markdown (MD) format.  The project will support both formats.
  * rdswift has confirmed that this is possible, and using Sphinx (which is natively supported by ReadTheDocs) also provides support for translation into other languages.

* [Confirmed] There will be two separate documents, with current working titles of "MusicBrainz User Guide" and "MusicBrainz Developer Guide" respectively.  Titles will be finalized prior to initial publication.

* [Confirmed] The documents will be hosted on ReadTheDocs.

* [To Be Confirmed] Each document will be accessed via a subdomain of the "musicbrainz.org" domain.  Suggested URLs are "https://docs.musicbrainz.org" and "https://developer-docs.musicbrainz.org", although these are subject to change.


## Configuration Options

The following provides information about the possible configurations being considered.  Note that not all options support all of the preferences expressed.  A comparison table of the options under consideration is presennted in a separate section.

### Option 1r1b1p (1 repository, 1 branch, 1 ReadTheDocs project)

**Description:**

**Benefits:**

**Limitations:**

**Comments:**


### Option 1r2b1p (1 repository, 2 branches, 1 ReadTheDocs project)

**Description:**

**Benefits:**

**Limitations:**

**Comments:**


### Option 1r2b2p (1 repository, 2 branches, 2 ReadTheDocs projects)

**Description:**

**Benefits:**

**Limitations:**

**Comments:**


### Option 2r1b1p (2 repositories, 1 branch per repository, 1 ReadTheDocs project)

**Description:**

**Benefits:**

**Limitations:**

**Comments:**


### Option 2r1b2p (2 repositories, 1 branch per repository, 2 ReadTheDocs projects)

**Description:**

**Benefits:**

**Limitations:**

**Comments:**


## Options Comparison Table

|                                  | 1r1b1p | 1r2b1p | 1r2b2p | 2r1b1p | 2r1b2p |
| :------------------------------- | :----: | :----: | :----: | :----: | :----: |
| Number of GitHub repos           |   1    |   1    |   1    |   2    |   2    |
| Number of branches per repo      |   1    |   2    |   2    |   1    |   1    |
| Number of ReadTheDoc projects    |   1    |   1    |   2    |   1    |   2    |
| Can publish each doc separately  |   ?    |   ?    |  yes   |   ?    |  yes   |
| Can have separate subdomain URLs |   ?    |   ?    |  yes   |   ?    |  yes   |


## Recommendations


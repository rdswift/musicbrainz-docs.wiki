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

**Description:** A single GitHub repository with a single branch feeding into a single ReadTheDocs project.

**Benefits:**

* Simplest setup and maintenance.

* No confusion over multiple branches or repositories.

* ReadTheDocs configuration is straightforward.

**Limitations:**

* No versioning support for different documentation states (e.g., draft vs. live).

* It might be difficult to test changes before deploying them.

**Comments:** This option is usually best suited for small-scale projects where versioning and staged development are not critical concerns.

### Option 1r2b1p (1 repository, 2 branches, 1 ReadTheDocs project)

**Description:** A single GitHub repository with two branches (e.g., `main` and `dev`) managed under a single ReadTheDocs project.

**Benefits:** 

* Supports versioning while maintaining a simple repository structure.

* Allows testing of changes before merging into main.

* Works well with ReadTheDocs' built-in branch handling.

**Limitations:**

* Requires careful branch management to prevent unintended deployments.

* Might introduce confusion for editors or maintainers unfamiliar with branching strategies.

**Comments:** This strikes a good balance between simplicity and flexibility, but careful branch management is necessary to prevent accidental publishing.

### Option 1r2b2p (1 repository, 2 branches, 2 ReadTheDocs projects)

**Description:** A single GitHub repository with two branches (e.g., `main` and `dev`), but each branch has a dedicated ReadTheDocs project.

**Benefits:**

* Provides a clear separation between stable and in-progress documentation.

* Avoids potential issues with ReadTheDocs' built-in branch handling.

**Limitations:**

* Requires managing two ReadTheDocs projects, which adds complexity.

* Higher administrative overhead to ensure both projects remain in sync.

### Option 2r1b1p (2 repositories, 1 branch per repository, 1 ReadTheDocs project)

**Description:** Two separate repositories (e.g., `docs` and `dev-docs`), each with a single branch, but ReadTheDocs is configured to pull from both as needed.

**Benefits:**

* Clear separation between stable and in-progress documentation.

* Each repository has a clear purpose, reducing confusion.

**Limitations:**

* Requires configuring ReadTheDocs to handle multiple repositories, which can be complex.

* Contributors need to navigate between repositories, increasing friction.

**Comments:** This option provides strong separation but adds complexity in coordinating between repositories and ensuring ReadTheDocs handles them properly.

### Option 2r1b2p (2 repositories, 1 branch per repository, 2 ReadTheDocs projects)

**Description:** Two separate repositories, each with its own ReadTheDocs project.

**Benefits:**

* Maximum separation of concerns between live and draft documentation.

* Allows distinct ReadTheDocs settings per repository.

**Limitations:**

* Most complex setup in terms of maintenance.

* Requires contributors to understand multiple repositories and projects.

* High administrative burden.

**Comments:** While this approach provides the most organizational separation, the high maintenance effort makes it less desirable unless absolutely necessary.

## Options Comparison Table

|                                  | 1r1b1p | 1r2b1p | 1r2b2p | 2r1b1p | 2r1b2p |
| :------------------------------- | :----: | :----: | :----: | :----: | :----: |
| Number of GitHub repos           |   1    |   1    |   1    |   2    |   2    |
| Number of branches per repo      |   1    |   2    |   2    |   1    |   1    |
| Number of ReadTheDoc projects    |   1    |   1    |   2    |   1    |   2    |
| Can publish each doc separately  |   ?    |  yes   |  yes   |   no   |  yes   |
| Can have separate subdomain URLs |   ?    |  yes   |  yes   |  no    |  yes   |


## Recommendations

Based on the analysis, option 2 (1r2b1p) is the recommended approach. It provides a balance between simplicity and flexibility, allowing versioning and staged development while keeping maintenance overhead manageable. Careful branch management will be necessary, but the benefits of maintaining a structured workflow outweigh the complexities introduced by multi-repository setups.
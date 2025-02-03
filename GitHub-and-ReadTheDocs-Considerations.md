There have been a number of different suggestions and preferences expressed with respect to the setup of the MusicBrainz documentation on GitHub and ReadTheDocs.  All have their potential benefits, however not all are mutually compatible.  This review is intended to provide additional analysis and a clear means of evaluating the various options available, so that the "correct" (i.e. best compromise) option can be agreed upon to move forward.

## Assumptions

The following are the assumptions upon which the analysis is based:

* [Confirmed] The documentation will be developed using Sphinx, and individual pages can be provided in either restructuredtext (reST) or markdown (MD) format.  The project will support both formats.
  * @rdswift has confirmed that this is possible, and using Sphinx (which is natively supported by ReadTheDocs) also provides support for translation into other languages.

* [Confirmed] Only the latest version of each of the documents will be available (hosted on ReadTheDocs).  Revision tracking will be available through GitHub if required.

* [To Be Confirmed] New / revised translation strings are added / updated within the repository.  This includes creating / updating the template (\*.pot) files as well as the translation (\*.po) files for each of the current translation languages.

* [Confirmed] New translation languages are initially set up on Weblate.

* [To Be Confirmed] When a new language is set up for translation on Weblate, the translation (\*.po) files are added within Weblate based on the template (\*.pot) files at the time the new language is set up, and then pushed to the GitHub repository.

* [To Be Confirmed] When translations are performed on Weblate, they are transferred to the GitHub repository via a commit pushed to the branch.

* [To Be Confirmed] A consistent style will be used across all MetaBrainz documentation projects, possibly with different color schemes used to differentiate the different projects and/or documents.


## Constraints

Constraints are conditions that must be met for an option to be considered going forward.  Constraints are considered "non-negotiable".  If an option is allowed to not meet a constraint, then that constraint is actually a preference and should be considered as such during the analysis and decision-making process.

* [Confirmed] There will be two separate documents, with current working titles of "MusicBrainz User Guide" and "MusicBrainz Developer Guide" respectively.  Titles will be finalized prior to initial publication.

* [Confirmed] The documents will be hosted on ReadTheDocs.

* [To Be Confirmed] Each document will be accessed via a subdomain of the "musicbrainz.org" domain.  Suggested URLs are "https://docs.musicbrainz.org" and "https://developer-docs.musicbrainz.org", although these are subject to change.

* [Confirmed] Translation to other languages will be managed through Weblate.


## Preferences

Preferences are considered "nice to have" items, and do not necessarily need to be met for an option to be recommended.  If something is a "must have", it should be listed as a contraint rather than as a preference.  Preferences should be ranked in order of priority, or at least rated from high to low so that each can be given an appropriate weighting during evaluation of the options.  The final decision maker(s) should determine the ranking (or rating) of each of the preferences.

During the ongoing discussions regarding this documentation project there have been a number of preferences expressed by the participants.  Until each has been assigned a ranking (or rating), the analysis assumes that all should be given equal weight during the evaluation of the options.  The preferences include:

* [Not Rated] Both documents should be managed through a single repository.

* [Not Rated] Both documents should be managed through the same branch (assumes a single repository).

* [Not Rated] The documents should be updated on ReadTheDocs automatically as soon as the repository on GitHub is updated via a push or merge of a pull request.

* [Not Rated] The documents should be updated on ReadTheDocs independently of one another.

* [Not Rated] Both documents should be managed under the same project on ReadTheDocs.

* [Not Rated] The revised document site resulting from a pull request to a document should be able to be previewed via the Internet prior to the pull request being merged.

* [Not Rated] Even though only one version (the latest) of each document will be available on ReadTheDocs, each document will have a version number in the format YYYY-MM-DD.X (where "X" is a sequential number in case there are multiple publications of a document on the same day).

* [Rated High] Configuration should be such that the ongoing effort required to update and maintain the documentation is minimized.


## Considerations

This section provides some information for possible consideration when evaluating the options and selecting the path forward.

### Single ReadTheDocs project for both documents

This may be possible, but I (@rdswift) have yet to find an example (or guideline) of how this would be implemented.  Perhaps this would be done as a sub-project, however my understanding is that this would need to be served under the same URL, and would make it difficult (if even possible) to serve the document in different languages.  For this reason I suggest that this be ranked as a low priority when evaluating options.

### Single GitHub repository for both documents

This is certainly possible, although it requires some additional software (Sphinx plugins) and is a bit more complex to set up initially.  In fact, the two documents (User Guide and Developer Guide) for ReadTheDocs itself are set up in a single branch in a single repository (different subdirectories of a common "doc" directory).  There may be some potential benefits to this such as a single copy of pages that are shared between both documents (e.g. Code of Conduct), althou I (@rdswift) haven't yet found a way to make it work.  I believe that it is possible to use different themes / color schemes for the different documents, but I have yet to confirm that.

My (@rdswift) understanding is that each of the documents is managed under its own project on ReadTheDocs, with each project pointing to the same repository and branch.  That being the case, I can confirm that a push or merging a pull request to the branch would trigger a build / publication of both documents.  There may be a way to limit this to publishing only the impacted document, but I haven't found one yet.

Additionally, having both documents complicates managing the translation \*.pot, \*.po and \*.mo files.

### Document version numbering

The preference to assign a version number in the format YYYY-MM-DD.X (where "X" is a sequential number) may be problematic if the documents are updated on ReadTheDocs automatically on a push or merge of a pull request on the branch.  This version number would need to be manually updated in the appropriate `conf.py` file in the branch or there would have to be some mechanism to automatically track the last version number of the document so that the sequence number could be calculated and then update the configuration file.  I (@rdswift) don't believe that there is sufficient benefit to assigning the sequence number to warrant the additional effort.  My suggestion is to use the date only, or the date and time if addtional granularity is required, which can be automatically set in the `conf.py` file.

### Translation to other languages

My (@rdswift) understanding is that Weblate will not automatically create / update the translation template (\*.pot) or translation (\*.po) files when the source \*.rst or \*.md files are updated.  If that is the case, these additions / updates will have to be done manually when updating the documention.  This is the way it is currently handled for the Picard User Guide, and a script has been developed to (re-)build the files as required.  If not done as the final step on a commit (push or pull request merge) to help avoid merge conflicts, it can be done as a separate commit initiated by the maintainer performing the push / merge, at any time after the initial push / merge.

My (@rdswift) assumption is that when translations are performed on Weblate, they are transferred to the GitHub repository via a commit pushed to the branch.  This is how it is being done for the Picard User Guide project.  Since the intent is that a push will automatically trigger an update to the published documents, this will require that all translation quality assurance review/approval must be managed via Weblate.

## Configuration Options

The following provides information about the possible configurations being considered.  Note that not all options support all of the preferences expressed.  A comparison table of the options under consideration is presented in a separate section.


### Option 1r1b1p (1 repository, 1 branch, 1 ReadTheDocs project)

**Description:**

A single GitHub repository with a single branch managed under a single ReadTheDocs project.

**Benefits:**

* Simple maintenance of document content because it is not spread over multiple branches or repositories.

* Allows sharing pages that are included in both documents (e.g. Code of Conduct), with a corresponding reduction in translation effort.

**Limitations:**

* It may be difficult to preview changes on-line before deploying them.

* It may not be possible to publish the documents with different domain names.

* It will make publishing in different languages difficult (if even possible) because one of the documents would need to be published as a sub-project of the other.

**Comments:**

This option is usually best suited for small-scale, single document projects where versioning and staged development are not critical concerns.

The option does not appear to comply with the constraints regarding publication under different subdomains of the "musicbainz.org" domain and ability to publish different languages.


### Option 1r1b2p (1 repository, 1 branch, 2 ReadTheDocs projects)

**Description:**

A single GitHub repository with a single branch managed under a separate ReadTheDocs project for each document.

**Benefits:**

* Simple maintenance of document content because it is not spread over multiple branches or repositories.

* Allows sharing pages that are included in both documents (e.g. Code of Conduct), with a corresponding reduction in translation effort.

* Allows (manually via ReadTheDocs) publishing each document separately from the other.

* Allows each document to have a different version number from the other (when published manually via ReadTheDocs).

* Allows each document to be published (hosted) with a separate domain name.

**Limitations:**

* Requires additional software (Sphinx plugins) and some additional initial setup effort.

* Changes to the branch (for either document) will trigger automatic publishing of both documents.

**Comments:**

This is actually the way that ReadTheDocs manages their own "User Guide" and "Developer Guide" documents.

This option appears to comply with all of the constraints that have been identified.


### Option 1r2b1p (1 repository, 2 branches, 1 ReadTheDocs project)

**Description:**

A single GitHub repository with two branches (one for each document) managed under a single ReadTheDocs project.

**Benefits:** 

* Clear separation of document content within the repository.

* Ability to publish each document independently of the other.

**Limitations:**

* Requires duplication of pages and information common to both documents.

* It may be difficult to preview changes on-line before deploying them.

* It may not be possible to publish the documents with different domain names.

* It will make publishing in different languages difficult (if even possible) because one of the documents would need to be published as a sub-project of the other.

**Comments:** 

The option does not appear to comply with the constraints regarding publication under different subdomains of the "musicbainz.org" domain and ability to publish different languages.


### Option 1r2b2p (1 repository, 2 branches, 2 ReadTheDocs projects)

**Description:**

A single GitHub repository with two branches (one for each document), but each branch has a dedicated ReadTheDocs project.

**Benefits:**

* Provides a clear separation between the two documents.

* Allows publishing each document separately from the other.

* Allows each document to have a different version number from the other.

**Limitations:**

* Requires duplication of pages and information common to both documents.

* Could lead to confusion due to managing multiple branches (e.g. updating include requirements, support scripts, GitHub workflows)

* Complex workflow and approval process.

* Higher administrative overhead to ensure both projects remain in sync.

**Comments:** 

This option appears to comply with all of the constraints that have been identified.


### Option 2r1b1p (2 repositories, 1 branch per repository, 1 ReadTheDocs project)

**Description:**

Two separate repositories (e.g., `docs` and `dev-docs`), each with a single branch, but ReadTheDocs is configured to pull from both as needed.

**Benefits:**

* Each repository has a clear purpose, reducing confusion.

* Ability to publish each document independently of the other.

* Allows different access permissions for each document.

**Limitations:**

* Requires duplication of pages and information common to both documents.

* Requires configuring ReadTheDocs to handle multiple repositories, which can be complex.

* Contributors need to navigate between repositories.

* It might be difficult to preview changes on-line before deploying them.

* It may not be possible to publish the documents with different domain names.

* It will make publishing in different languages difficult (if even possible) because one of the documents would need to be published as a sub-project of the other.

**Comments:**

This option provides strong separation but adds complexity in coordinating between repositories and ensuring ReadTheDocs handles them properly.

The option does not appear to comply with the constraints regarding publication under different subdomains of the "musicbainz.org" domain and ability to publish different languages.


### Option 2r1b2p (2 repositories, 1 branch per repository, 2 ReadTheDocs projects)

**Description:**

Two separate repositories, each with its own ReadTheDocs project.

**Benefits:**

* Each repository has a clear purpose, reducing confusion.

* Ability to publish each document independently of the other.

* Allows distinct ReadTheDocs settings per repository.

* Allows different access permissions for each document.

**Limitations:**

* Requires duplication of pages and information common to both documents.

* Contributors need to navigate between repositories.


**Comments:**

While this approach provides the most organizational separation, the high maintenance effort makes it less desirable unless absolutely necessary.

This option appears to comply with of the constraints that have been identified.


## Options Comparison Table

|                                        | 1r1b1p         | 1r1b2p          | 1r2b1p         | 1r2b2p | 2r1b1p         | 2r1b2p |
| :------------------------------------- | :------------: | :-------------: | :------------: | :----: | :------------: | :----: |
| Number of GitHub repositories          | 1              | 1               | 1              | 1      | 2              | 2      |
| Number of branches per repository      | 1              | 1               | 2              | 2      | 1              | 1      |
| Number of ReadTheDoc projects          | 1              | 2               | 1              | 2      | 1              | 2      |
| Can share common material between docs | yes            | yes             | no             | no     | no             | no     |
| Separate access rights per document    | no             | no              | no             | no     | yes            | yes    |
| Can publish each doc separately        | no<sup>1</sup> | yes<sup>2</sup> | yes            | yes    | no<sup>1</sup> | yes    |
| Can have separate subdomain URLs       | no<sup>1</sup> | yes             | no<sup>1</sup> | yes    | no<sup>1</sup> | yes    |
| Can publish other languages            | no<sup>3</sup> | yes             | no<sup>3</sup> | yes    | no<sup>3</sup> | yes    |
| Pull request preview available         | yes            | yes             | yes            | yes    | yes            | yes    |

Notes:
1. One document will be published as a sub-project of the other document.
2. If published manually from the document's ReadTheDocs project.
3. Currently assumed because one document will be published as a sub-project of the other document.  This is normally how other language translations are handled.

Note that none of the options examined utilize a `draft` branch to prepare changes to the documentation for preview prior to publishing.  It is assumed that this preview function will be done by reviewing the pull request builds (against the appropriate branch) processed on the ReadTheDocs project.  There is also a utility in the repository that has been developed to allow the user to build the site HTML files locally for review.


## Recommendations

Based on the analysis, it appears that options "1r1b1p", "1r2b1p" and "2r1b1p" fail to comply with the constraints regarding publication under different subdomains of the "musicbainz.org" domain and ability to publish different languages.  As such, they should be removed from consideration.

Of the remaining three, we need to weigh the impact of the differentiators:
* having separate access rights per document
* ability to publish each document separately from the other
* sharing common material between the documents
* ease of managing the documents

Having separate access rights per document and being able to publish each document separately from the other, both imply that each document is maintained in a separate GitHub repository with its own ReadTheDocs project.  This would also simplify managing the translation files for each document, and allow the translations of each to happen at a different pace, with one document possibly being released in a different language before the other.

Since sharing common material between documents will result in reduced work in maintaining and translating these common items in addition to avoiding the work of trying to keep the items synchronized, it would normally be suggested that this should carry more weight when evaluating the options.  Unfortunately, we have not yet found a way to make this work using a single repository, so cannot confirm that potential benefit.

As such, the recommended option is "2r1b2p" which means two GitHub repositories (one for each document), one `main` branch within each repository, and separate ReadTheDocs projects for each of the documents (repositories).

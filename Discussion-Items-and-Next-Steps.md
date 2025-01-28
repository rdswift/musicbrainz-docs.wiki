## Discussion Items Regarding MusicBrainz Documentation

* Use of markup / markdown (using [MkDocs](https://www.mkdocs.org) rather than Sphinx)

* MeB customized RTD themes (such as [BookBrainz](https://bookbrainz-user-guide--20.org.readthedocs.build/en/20/#home/) proposed theme)

* Owner for the project on ReadTheDocs (should be MetaBrainz account)


## Agreed Path Forward

* Create separate documents for **User Guide** and **Developer Guide**.

* Use a single GitHub repository for both guides, separate from the `musicbrainz-server` repository.

* Each document to be in its own branch.  Suggest `user_guide` and `developer_guide` as the branch names.

* Both documents will be published and hosted on ReadTheDocs.

* Appropriate **musicbrainz.org**-based URLs will be created pointing to the documents on ReadTheDocs.  [More information](https://docs.readthedocs.com/platform/stable/guides/redirects.html).

* Only the latest version of each document will be available on ReadTheDocs.  The revision history is maintained on the GitHub repository.

* The version number will be in the form **YYYY-MM-DD.X**, where X is a sequential number starting at zero to allow multiple versions to be published on the same day.

* A push or merging a pull request to either document branch will automatically trigger workflows on that branch to verify (lint) the files in the repository, and initiate a build / publish action on ReadTheDocs.

* Creating or modifying a pull request to either document branch will automatically trigger workflows on that branch to verify (lint) the files in the repository, and initiate a build action on ReadTheDocs (but not publish).  This allows for easily reviewing the output resulting from the proposed changes.

* Move as much as possible away from the wiki to the ReadTheDocs documents.  As a minimum, this should include anything that needs to be curated or is pretty much "static".

* Use [MkDocs](https://www.mkdocs.org) to build the documentation rather than Sphinx.  **[To Be Confirmed Following Discussion Above]**

* Use the same theme as currently proposed for [BookBrainz](https://bookbrainz-user-guide--20.org.readthedocs.build/en/20/#home/), perhaps using different colour schemes for the new documents.  **[To Be Confirmed Following Discussion Above]**

* The project must support translation into other languages.  This is not to be set up until after the English language site is (substantially) complete and published.


## Next Steps (High Level Activities)

* Create the new `user_guide` and `developer_guide` branches, empty except for the `.readthedocs.yaml` and `requirements.txt` files, and a basic `mkdocs.yml` file.

* Develop and document a review and approval process for the creation and updating of the documents in the repository.

* Add the GitHub workflow files to automatically verify (lint) the files in the repository based on changes to the `user_guide` and `developer_guide` branches, or pull requests entered or updated against these branches.

* Add the necessary files to specify the MeB customized themes for the documents.

* Create the documentation project on ReadTheDocs.

* Configure ReadTheDocs to perform builds on pull requests (but not publish).

* Set up the documents table of contents structures in the `mkdocs.yml` files in the `user_guide` and `developer_guide` branches.

* Convert the documentation pages from the existing wiki pages or previously developed RestructuredText (\*.rst) pages and add them to the appropriate `user_guide` and `developer_guide` branch via a pull request against each branch.

* Configure ReadTheDocs to perform builds and publish on pushes or merging pull requests.

* Merge the pull request with the initial documentation.  This should result in the documents being published on ReadTheDocs.

* Create the appropriate **musicbrainz.org**-based URLs pointing to the documents on ReadTheDocs.  [More information](https://docs.readthedocs.com/platform/stable/guides/redirects.html).

* Update the links on the **\*.MusicBrainz.org** sites to point to the new documents on ReadTheDocs.

* Remove the superceded documentation from the wiki, and restructure the remaining wiki documentation so that it can be linked as required from the documents on ReadTheDocs.  One suggestion is to arrange the pages under an index page for each topic group, where the topic group index could be linked from the documents on ReadTheDocs.

## Assumptions

* There are separate sites for the published **User Guide** and **Developers Guide** documentation.

* The documentation for both sites is managed through a single repository, containing only the documentation.

* Each site is contained within a separate branch within the repository, such as `user_guide` and `developer_guide`.

* Pull requests and pushes against each of the `*_guide` branches will trigger basic checks (linting, etc.) automatically.  If the checks complete successfully, the documentation site HTML files will be automatically generated and posted to a **test** / **beta** / **draft** site specific to the branch being updated.  This is to allow a live review of the site with the proposed changes included.

* A manual trigger (or possibly a release event) against each of the `*_guide` branches will trigger basic checks (linting, etc.) automatically.  If the checks complete successfully, the documentation site HTML files will be automatically generated and posted to a **live** site specific to the branch.  This will need to be carefully thought out because it may not be (easily) possible to publish only one of the branches using a release event on the repository.

* The **test** sites and **live** sites are self-hosted.  This provides the greatest flexibility, and should not be an issue because the content on the sites is basically static.

## Workflow Processes

### Site Update Proposals / Requests

### Publishing Updates / Releases

# Questions Regarding Proposed New RTD Site

The following are some questions to consider with respect to developing the MusicBrainz documentation site(s) on RTD.  The first set of questions **may** impact the settings on RTD, with other questions following.

### Questions that may impact setup on RTD

* Do we want to serve prior versions of the documentation or just the current / latest version?  (rdswift recommendation is to only serve the latest version. wileyfoxyx recommendation is to serve the prior version for important pages or those that have higher chance of being updated often, and latest version for the rest of the documentation.)

* What do we want as the version number?  (rdswift suggestion is to use the date the version was published in the form YYYY-MM-DD.)

* Do we want to (eventually) allow the site to be translated so that it can be served in other languages?  (rdswift suggestion is yes.  This **may** impact the way that the language-specific style guides are presented.  Currently they are shown in English with a version for the specific language following, which is not always a direct translation.)

* Do we want to include the documentation as a new branch of the `musicbrainz-server` repo, or as a separate repo, or in the `master` or `production` branch?  (rdswift suggests a new branch, possibly called `documentation`, in the `musicbrainz-server` repo, because this might allow automatically updating some of the content such as database schema.  This decision may also impact user access settings such as who is allowed to authorize GitHub actions, and approve or merge changes.  Can a branch be set up with different access permissions from the rest of the repo?  mayhem suggests a new repo "for better fine grained access controls.")

* Do we want the RTD site to be updated automatically whenever there is a commit pushed to the branch or a PR merged, or do we only want the RTD site updated manually?  (rdswift suggests that it be updated automatically on a push or merge. mayhem agrees on that, "but there are a lot of commits to `mb-server`, so that may speak for a separate repo.")

### Additional Questions

* Do we use separate RTD sites for "User" and "Developer" documentation, or use different sections in the same documentation site?  (rdswift comment is that using different sites would allow us to easily differentiate the documentation, perhaps even using different colour schemes.)

* What do we want on the RTD site and what do we want on a wiki site?  (rdswift recommends putting as much content as possible on the RTD site, leaving the wiki for user-contributed and user-managed content such as specific hints and tips regarding usage, and lists of things like user scripts that may change frequently.  In addition to things that are pretty much static, anything that requires MusicBrainz team approval should be on the RTD site so that changes are tracked through the git repository and the content is curated with a set approval process.  This would include things like Style Guides and Code of Conduct as an absolute minimum.  The goal should be that the RTD site is as stand-alone and complete as possible, and be the first choice for user documentation. wileyfoxyx agrees with that, but thinks that some of the popular user-contributed pages might be put on the RTD site with a relevant note asking users to check the prior version on wiki.)

* How do we want to handle linking back to the wiki from the RTD site?  (rdswift suggests that top level topic index/landing pages be created on the wiki to server as the link points from the RTD site.  This will provide a stable link for RTD and still allow the users to manage the lists and access points to the user-contributed content, which will likely be more dynamic than the RTD site content.)

* How do we handle links from the wiki and the MusicBrainz site to the RTD site?  (rdswift expects this to be much easier than linking to the wiki because the RTD site navigation links will be more consistent and considerably less dynamic.  Links from the wiki and MusicBrainz site can be context-sensitive, and should be opened in a new tab/window so as to avoid losing the user's workflow.)

* How do we want to handle acknowledging contributors and appealing for new contributors?  (rdswift suggests including a page on the RTD site in the first section identifying / acknowledging the people that have contributed similar to that for the [Picard User Guide](https://picard-docs.musicbrainz.org/en/about_picard/acknowledgements.html), and include the information on how others may help out.  Perhaps we can use something similar to [CONTRIBUTING.md](https://github.com/metabrainz/musicbrainz-docs/blob/main/CONTRIBUTING.md) located on the "proof of concept" repository.)

* How do we want to handle the review and approval process?  Need to consider who has access and what role they play in the process.

* Do we want any GitHub actions set up for things like tests such as RST linting, and a test build of the site?  (rdswift assumes that, if so, these actions should complete successfully before a PR can be merged.)
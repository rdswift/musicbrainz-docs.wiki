# Questions Regarding Proposed New RTD Site

The following are some questions to consider with respect to developing the MusicBrainz documentation site(s) on RTD.  The first set of questions **may** impact the settings on RTD, with other questions following.

### Questions that may impact setup on RTD

* Do we want to serve prior versions of the documentation or just the current / latest version?
    * rdswift recommendation is to only serve the latest version.
    * wileyfoxyx recommendation is to serve the prior version for important pages or those that have higher chance of being updated often, and latest version for the rest of the documentation.
    * Given the docs live in a repo with version control, so people can go look at history, I think serving the latest is just fine. Nothing should be updated anyway without someone else double-checking it (ideally the repo would require approval by a team member to merge, once we are live). - reo
    * Same as reo, if this is being served via version control, which has dev oversight, I don't see a point in surfacing older versions (unless it is unobtrusive and no extra work) - aerozol
    * bitmap +1 to serving only the latest version

* What do we want as the version number?
    * rdswift suggestion is to use the date the version was published in the form YYYY-MM-DD.
    * YYYY-MM-DD.X (with X being a number starting at 0) is what we use in MBS nowadays to allow for cases where there's two releases on the same day (for example for fixing an error that slipped through). - reo
    * bitmap +1 to following musicbrainz-server's versioning scheme

* Do we want to (eventually) allow the site to be translated so that it can be served in other languages?
    * rdswift suggestion is yes.  This **may** impact the way that the language-specific style guides are presented.  Currently they are shown in English with a version for the specific language following, which is not always a direct translation.
    * Not only want to but must, but that's a second step after getting the whole setup working. Language-specific guidelines should stay as they are for now until we can actually translate them, we can discuss possible changes once we can (it's unclear anyway whether we should translate line per line like server code or on bigger chunks, I'd be happy with the whole page or at least whole segments being translatable in a more free-form way than for the site itself). - reo
    * bitmap concurs with the above

* Do we want to include the documentation as a new branch of the `musicbrainz-server` repo, or as a separate repo, or in the `master` or `production` branch?
    * rdswift suggests a new branch, possibly called `documentation`, in the `musicbrainz-server` repo, because this might allow automatically updating some of the content such as database schema.  This decision may also impact user access settings such as who is allowed to authorize GitHub actions, and approve or merge changes.  Can a branch be set up with different access permissions from the rest of the repo?
    * mayhem suggests a new repo "for better fine grained access controls."
    * I would keep it separate for now until it's working properly, then we can consider more calmly whether it can be integrated further (whether we can actually serve it under /doc pages inside the MB page, for example, using MB interface, similar to current docs). - reo
    * bitmap +1 to separate repo
    * rdswift changed his mind.  Agree with separate repo.

* Do we want the RTD site to be updated automatically whenever there is a commit pushed to the branch or a PR merged, or do we only want the RTD site updated manually?
    * rdswift suggests that it be updated automatically on a push or merge.
    * mayhem agrees on that, "but there are a lot of commits to `mb-server`, so that may speak for a separate repo."
    * Updated on merge seems fine, not on push. We merge only a few things a day at most in MBS, so I don't imagine it'd be a problem even if it updated every time unrelated code gets merged (I'd assume it's a quick process?), but in any case, changing the repo is something to consider later IMO. - reo
    * bitmap +1 to update on push or merge if a separate repo (why not on push?)

* Do we want to host the site(s) on RTD or self-host (or use GitHub Pages)?
    * rdswift notes that we currently use GitHub Pages to serve the Picard User Guide.  Although it works, the code I put together to make it all work is a bit of a hack.  See the [index.html](https://github.com/metabrainz/picard-docs/blob/gh-pages/index.html) file for an example.  This will be **much** less of an issue if we are only going to serve the latest version of the site.
    * bitmap prefers keeping the docs accessible from the musicbrainz.org domain, whether that means setting up a custom domain for RTD, or self-hosting.  if they're 100% static pages, then the latter should not pose a burden and gives us more flexibility

### Additional Questions

* Do we use separate RTD sites for "User" and "Developer" documentation, or use different sections in the same documentation site?
    * rdswift comment is that using different sites would allow us to easily differentiate the documentation, perhaps even using different colour schemes.
    * This is something we should talk about with the MB team - differentiating the docs makes sense, but first question should be whether the end goal is even to live in RTD or whether we can do better I think. - reo
    * I am for separate sites from a UX point of view. Someone looking for developer documentation is very unlikely to be looking for style guidelines, and vice versa. e.g. if a user searches for "artist" in a styleguide wiki they will just get the style page/s they want. - aerozol
    * bitmap leans toward separate sites/subpaths mainly because of aerozol's UX/search argument

* What do we want on the RTD site and what do we want on a wiki site?
    * rdswift recommends putting as much content as possible on the RTD site, leaving the wiki for user-contributed and user-managed content such as specific hints and tips regarding usage, and lists of things like user scripts that may change frequently.  In addition to things that are pretty much static, anything that requires MusicBrainz team approval should be on the RTD site so that changes are tracked through the git repository and the content is curated with a set approval process.  This would include things like Style Guides and Code of Conduct as an absolute minimum.  The goal should be that the RTD site is as stand-alone and complete as possible, and be the first choice for user documentation.
    * wileyfoxyx agrees with that, but thinks that some of the popular user-contributed pages might be put on the RTD site with a relevant note asking users to check the prior version on wiki.
    * I'd probably expect to get rid of the wiki eventually anyway. If there's some stuff that *really* needs to be a wiki, it could possibly use [Discourse wiki posts](https://meta.discourse.org/t/editing-and-creating-wiki-posts/30801) - things I can think of are mostly only collaborative projects that are expected to live for a while and then be removed, like "here's a list of releases that need work, remove them once done". - reo
    * It's a good idea to start with styleguide and then see if we/anyone has the time and inclination to maintain more pages. If we have things like the CoC depends on if it is a Style RTD or a User Guide RTD, but I guess repeating the CoC can't hurt (as long as someone is maintaining it in this extra location). Sounds like you are keen to have it as a User Guide Bob, if you and wiley are keen that sounds fine. I would not commit myself to moving more than we need to, because of my limited time availability - aerozol
    * I think it is a bad idea to assume we will get rid of the wiki. Though it has caused some people headaches it is extremely useful, and I (and presumably other users too) use random old pages on there all the time. I suspect getting rid of it would be like how the old forums were completely removed and then we had to listen to promises to resurrect the posts for years, until they too tailed off... - aerozol
    * bitmap agrees with keeping the wiki for user pages/guides only and moving all style guidelines and developer documentation to RTD -- if we want to completely retire the wiki in the future, we should first make sure it's archived properly and that the replacement supports SSO

* How do we want to handle linking back to the wiki from the RTD site?
    * rdswift suggests that top level topic index/landing pages be created on the wiki to server as the link points from the RTD site.  This will provide a stable link for RTD and still allow the users to manage the lists and access points to the user-contributed content, which will likely be more dynamic than the RTD site content.
    * Why would we want to link to the wiki to begin with? The whole point is to replace the wiki. Specific links could exist temporarily for things that belong in the wiki until we have a better way. - reo
    * No need to link to the wiki imo? Main thing is that the wiki pages redirect to the RTD. Maybe a single link to the Wiki in the sidebar of the User guide RTD, though - aerozol
    * bitmap would need to see an example of a style guideline or piece of developer documentation that needs to link back to the wiki to understand this

* How do we handle links from the wiki and the MusicBrainz site to the RTD site?
    * rdswift expects this to be much easier than linking to the wiki because the RTD site navigation links will be more consistent and considerably less dynamic.  Links from the wiki and MusicBrainz site can be context-sensitive, and should be opened in a new tab/window so as to avoid losing the user's workflow.
    * MB already has /doc links, I expect we'd just replace them. Ideally RTD would work with /doc links and not be such a separate thing at all, but that might not be doable (or at least doable at first) so just changing the links is fine once they are stable-ish. - reo
    * bitmap sees that [RTD has some documentation on permalinks](https://docs.readthedocs.io/en/stable/guides/best-practice/links.html), but would also say that redirects from the old /doc/ URLs must be maintained by us

* How do we want to handle acknowledging contributors and appealing for new contributors?
    * rdswift suggests including a page on the RTD site in the first section identifying / acknowledging the people that have contributed similar to that for the [Picard User Guide](https://picard-docs.musicbrainz.org/en/about_picard/acknowledgements.html), and include the information on how others may help out.  Perhaps we can use something similar to [CONTRIBUTING.md](https://github.com/metabrainz/musicbrainz-docs/blob/main/CONTRIBUTING.md) located on the "proof of concept" repository.
    * The repo itself should acknowledge contributors by virtue of having commit history, but if we really feel a need to have a separate page in the docs for it, we can just add it. - reo
    * bitmap likes the idea of generating a list of contributors from the git history and publishing it
    * rdswift +1 to bitmap's suggestion.  I assume this would be from the new documentation repo, so would only include documentation (and translation) contributions, rather than MusicBrainz website contributions?

* How do we want to handle the review and approval process?  Need to consider who has access and what role they play in the process.
    * I would expect the MBS team + possibly Aerozol would be doing the approval / merging, but commenting, suggesting and reviewing should of course be open to anyone on github who wants to have a say. - reo
    * bitmap suggests setting up a custom docs team on github which can include MB contractors and other trusted contributors, and that PRs should require at least one approval from another team member before merging
    * rdswift +1 to bitmap's suggestion

* Do we want any GitHub actions set up for things like tests such as RST linting, and a test build of the site?
    * rdswift assumes that, if so, these actions should complete successfully before a PR can be merged.
    * While I haven't looked at what that implies exactly, it sounds sensible. Is it possible to also generate a test view that users and reviewers can check once the PR is open, but without affecting the official docs site since it's unmerged/unapproved? - reo
    * bitmap +1 to linting and likes the idea of a test build for reviewers to preview the changes if feasible
    * rdswift says, "Hey, we're programmers.  Anything is possible!"  Seriously though, we could set it up such that we can build the html and copy (rsync?) it to a test/beta server.  Might have to maintain a separate `publish` branch or something that would only be updated when we ant the resulting build to update the html documents on the production server.  There is already a utility to build the html files locally that I use to check individual pages (and basic navigation) with a browser.

**maymem's comments**: Very good set of questions! My opinion on all of these is that I agree with Bob Swift's thoughts here. Additional thoughts: Repo question: Having one repo is good for referring to constants that might need to be documented, but the release cycles/branches might make a separate repo better. given what was covered in the doc I am not longer sure that the same repo is the best idea. But, why would we need a branch with different access perms? I think the PR review process is good enough that we don't need to worry about that.
On commits automatically updatings: yes, we want that. But there are a lot of commits to mb-server, so that may speak for a separate repo.
As for the review/approval process, I really am thinking a separate repo is the way to go -- for better fine grained access controls.
For all other points in that doc: You've got your finger on the pulse, Bob Swift!

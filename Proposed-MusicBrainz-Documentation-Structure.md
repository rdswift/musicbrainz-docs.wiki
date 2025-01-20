# Proposed MusicBrainz Documentation Structure

This structure assumes two separate curated ReadTheDocs (RTD) sites for the "MusicBrainz User Guide" and "MusicBrainz Developers Guide" documentation.  It also assumes that there will be a wiki available to allow user-contibuted non-curated articles such as "How-Tos", "Tips & Tricks" and links to utilities / user scripts / etc.  This proposal does not address the structure or implementation of the user-contributed material, other than to suggest that the structure include one or more topic index / landing pages that can be linked from the curated RTD sites.

## MusicBrainz User Guide

This proposal suggests the following structure for the User Guide (subject to change based on discussion):

* Welcome Page (if no other page is selected when accessing the site)

* Getting Started
    * About MusicBrainz
        * MusicBrainz Database (general description only)
        * What can I do wiith MusicBrainz?
        * MetaBrainz Foundation (general description only)
    * Code of Conduct
        * Purpose
        * Community members
        * Auto-Editors
        * Bots
    * How to create an account (step-by-step instructions)
    * Beginner's Guide
        * Documentation
        * Web interface
        * Definitions
        * Adding a release
        * Pending/open edits
        * Guides
        * Software (i.e. Picard)
        * Discussion

* Introductory Guides
    * MusicBrainz terminology
    * Editing
    * Writing edit notes
    * Voting

* Style Guides
    * Overview
    * Detailed guidlines
        * Titles
        * Artist
        * Artist Credits
        * Release Group
        * Release
        * Recording
        * Work
        * Series
        * Place
        * Event
        * Aliases
        * Relationships
        * Unknown and Untitled
        * Specific Types of Releases
        * Classical Music
        * Miscellaneous
    * Language-specific guidelines (listed by language)

* How-Tos
    * Basic how-tos (some of these may refer to user-contributed info on the wiki)
        * Adding an Artist
        * Adding a Release
        * Using Artist Credits
        * Adding a Relationship
        * Using the Relationship Editor
        * Using Works
        * Adding an Event
        * Adding a Place
        * Adding a Series
        * Adding an Instrument (refers to process of entering a ticket)
        * Adding an Area (refers to process of entering a ticket)
        * Writing Edit Notes
    * Specific how-tos (some of these may refer to user-contributed info on the wiki)
        * Adding Standalone Recordings
        * Adding Cover Art
        * Adding a Disc ID
        * Searching Edits
        * Cancelling an Edit
        * Removing Entities
        * Identifying Labels
        * Working with AcoustIDs
        * Merging Releases
        * Merging Recordings
        * Splitting Artists
        * Reporting a User
        * Reporting an Issue (entering a ticket)
        * Proposing a New Relationship or Modification to the Style Guidelines
        * Tagging Files with Picard

* Frequently Asked Questions
    * General Questions
    * Account Questions
    * Editing Questions
    * Picard Questions


Note that that this initial proposed structure is currently reflected in the "[Proof of Concept](https://musicbrainz-docs-development.readthedocs.io/)" site, with some of the topic order slightly rearranged.


## MusicBrainz Developers Guide

This proposal suggests the following structure for the Developers Guide (subject to change based on discussion):

* Welcome Page (if no other page is selected when accessing the site)

* General Development
    * Introduction
    * Developer Resources
    * External Resources

* Clients and Libraries
    * Web Service
        * MusicBrainz API (with examples)
        * MusicBrainz API Searches
        * Cover Art Archive API
        * Event Art Archive API
    * Seeding / Release Editor Seeding
    * libmusicbrainz
    * libcoverart
    * libdiscid
    * Using OAuth2 with MusicBrainz
    * Bots (writing code to enter edits)

* MusicBrainz Database
    * Description
        * Data Overview
        * License
        * Commercial Use and Live Data Feed
    * Database Schema
        * Overview
        * Primary entities
        * Secondary entities
        * Entity complimentary data
        * Relationship table structure
        * Cover Art Archive table structure
        * CDStubs table structure
        * Frequent use cases
        * Undocumented tables (tables that have not yet been documented)
    * Database Download
        * Introduction
        * Download
        * File Descriptions
        * Licenses
    * Database Replication
        * What is included in replication
        * What is not included in replication

* MusicBrainz Server
    * Description
    * Installation and Setup
        * Setup from Docker Compose
        * Setup from source code
        * Support
        * Requirements
        * External Links (links to wiki articles?)

Note that that this initial proposed structure is currently reflected in the "[Proof of Concept](https://musicbrainz-docs-development.readthedocs.io/)" site, with some of the topic order slightly rearranged.


This is the official development roadmap for DRUD ddev UI.

## Planned Releases

### [v0.1.0](https://github.com/drud/ddev-ui/milestone/2) (MVP)

The intention of this milestone is to provide the basic functionality of adding, viewing, and toggling between apps. Areas of focus here are as follows:

* Browse all active apps.
* Start, stop, and restart apps.
* Add an app from a starting distribution

### [v0.2.0](https://github.com/drud/ddev-ui/milestone/3) (Basic App Management)

The intention of this milestone is to provide more control over the typical tasks when adding, modifying, or removing applications from ddev. Areas of focus here are as follows:

* Add an app from a local repo.
* Remove app
* Remove app and data
* Access ddev describe information
* Open site in new browser window

### [v0.3.0](https://github.com/drud/ddev-ui/milestone/14) (Style Guide and Designs)

The intention of this milestone is to change, disseminate, and practice our new workflow around design related asset creation, review, approval, and usage. We've moved towards the use of a global ddev style guide but these efforts are currently at different levels of completion and out of sync. By the end of this milestone, we intend to have the following issues addressed:

* Inventory of all remaining design asset needs.
* Recreate Jed's design assets in Sketch
* Key Screens / Componenets identified and design finalized/prototyped (fonts,logos, colors, spacing)
* Sync existing components between codebase and style guide
* Document and review design related requests with the team
* Convert/ Create React components built out and reskinned
* Site / App renamed to project
* Drupal 6 and Backdrop Support

### [v0.4.0](https://github.com/drud/ddev-ui/milestone/4) (Stability / Demobility)

The intention of this milestone is to provide a solid application for users to demo. Areas of focus here are as follows:

* Package security updates
* Basic error reporting / displaying
* Use `ddev list -j --continuous`
* Better config detection
* Integration Testing Strategy
* SUDO isolation and review
* Create new site warning when ddev returns a warning
* NPM build warnings
* Review Licensing
* Config settings for the app (ddev path #66)
* Bundle DDEV or merge repos?
* Building and signing tool updates

### [v0.4.1alpha](https://github.com/drud/ddev-ui/milestone/15) (Alpha Release)

The intention of this milestone is to provide a demo for user to provide feedback. Areas of focus here are as follows:

* Package and sign applications
* Release created and tagged, documented
* Distrubtion
* Landing pages, tutorials, branding, etc
* Alpha Support channel created?
* User Tests?

### [v0.5.0](https://github.com/drud/ddev-ui/milestone/5) (Workflow Improvements)

The intention here is to make it easier for developers to save/restore from a local backup as well as create a cloned copy. Areas of focus here are as follows:

* Save a code + database + files archive
* View list of all saved snapshots
* Restore from backup w/select drop down.
* Clone current app

### [v0.6.0](https://github.com/drud/ddev-ui/milestone/6) (Notifications)

The intention of this milestone is to allow end-users to receive notifications when long standing tasks (downloads, imports, etc) are complete. Areas of focus here are as follows:

* OS compatibility testing
* User preference granularity on the types of alerts received.
* Alerts for process completion

### [v0.7.0](https://github.com/drud/ddev-ui/milestone/7) (App Search)

The intention of this milestone is to help users manage multiple apps (dozens or more) by providing the ability to search, sort, and filter the app dashboard. Areas of focus here are as follows:

* Filter by app name, app type
* Sort apps by last updated, creation date, or name

### [v0.8.0](https://github.com/drud/ddev-ui/milestone/8) (Hooks and Containers)

The intention of this milestone is to help surface more advanced features and functionality, including the ability to view configurations related to services and pre/post hooks as well as pull from a library of pre-existing solutions for each. Areas of focus here are as follows:

* ddev exec calls
* Trigger specific pre/post hooks
* View/edit hooks configuration
* View/edit container configuration

### [v0.9.0](https://github.com/drud/ddev-ui/milestone/9) (Support)

The intention of this milestone is to ensure the application is providing proper instructions, helper text, and access to additional resources if/when they are blocked. Areas of focus here are as follows:

* FAQs
* ddev UI documentation
* Published support policy
* Send crash report
* Contact Us

### [v0.10.0](https://github.com/drud/ddev-ui/milestone/10) (Performance, Security, & Bugs)

While we plan on addressing these themes along the way, it's important that we have a 1st class focus on this as we end the first leg of the roadmap. Areas of focus here are as follows:

* Performance benchmarks (manual and automated).
* Bug list review and prioritization.
* End-user feedback review and ticket generation.

### [v1.0.0](https://github.com/drud/ddev-ui/milestone/11) (Official Release)

The intention of this release is to ensure we finalize all the non-development related items that are necessary to support our project, including landing pages, tutorials, branding, etc.

## Future Releases

### [v1.1.0](https://github.com/drud/ddev-ui/milestone/12) (Wishlist: Short-term)

These are items that are out of scope from 1.0, but likely to make it in on the longer roadmap.

#### (3rd Party Hosting)
The intention of this milestone is to add apps directly from a supported 3rd party integration and begin importing databases and files. Areas of focus here are as follows:

* User preferences
* Authenticate against 3rd party provider.
* View list of available apps.
* Create a local app from 3rd party provider.
* Import database and/or files from a specific environment.


### [v1.2.0](https://github.com/drud/ddev-ui/milestone/13) (Wishlist: Long-term)

These are items that are out of scope from v1.0 but are much more speculative in nature because there are many unknowns, it could take a lot of effort, or it's unclear if this fits within the goals of our project and its end-users.

## Previous Releases

* [v0.0](https://github.com/drud/ddev-ui/milestone/1) (Hello World)
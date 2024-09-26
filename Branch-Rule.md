## Github Flow

<div align="center">
<img src="https://github.com/FakeNewsDetectionFYP/CREDISCAN/blob/main/Gitflow.png?raw=true" alt="Git Flow Diagram" width="80%" height="500px">
</div>

> 1.  _**Master Branch**_
> * The only long-living branch that is always in a release-ready and production-ready state. All releases are tagged and merged into the master branch once they are ready to go live.

> 2.  _**Feature Branches (feature/name-task)**_
> * New features are developed in feature branches, which are linked to specific Story or Task tickets. Once completed, these branches are merged into the develop branch for further testing and refinement.

> 3.  _**Develop Branches**_ 
> * The main branch where features are merged after being tested and approved. It is considered the pre-release environment where the product evolves with newly added features.

> 4.  _**Release Branches (release/x.y.z)**_ 
> * When a set of features is ready for release, a release branch is created from the develop branch. It contains all changes that are being prepared for the final release. After final testing, it is tagged with a version number and merged into master.
> > * _Version Number Convention_
> > > - `x`: Major version for significant changes or backward-incompatible updates.
> > > - `y`: Minor version for backward-compatible features or improvements.
> > > - `z`: Patch version for bug fixes or small changes that don't introduce new features.

> > > _Example_
> > > * _release/1.0.0_: The first major release
> > > * _release/1.1.0_: A minor feature update
> > > * _release/1.1.1: A patch release with bug fixes_

> 5.  _**Bugfix Branches (bugfix/name-task)**_ 
> * A bugfix branch is used to resolve issues related to bugs, either high, medium, or low priority. Once resolved and tested, it is merged into the develop branch and eventually into the release and master branches.

> 6.  _**Hotfix Branches (hotfix/name-task)**_
> * Critical fixes for urgent bugs are handled in the hotfix branches, which are branched from the latest tagged release in the master branch. Once resolved, the hotfix is immediately merged back into both master and develop branches to ensure production stability.

> 6.  _**Pull Requests**_ 
> * Before any branch (feature or bugfix) is merged into master, a Pull Request (PR) must be created. The PR should be reviewed and approved by at least one developer, ensuring high-quality code and comprehensive test coverage.

> 6.  _**Tagging**_ 
> * Once the release or hotfix is ready, it is tagged with a version identifier (e.g., v1.0.0). This tag signifies a stable, production-ready release that is merged back into the master branch.
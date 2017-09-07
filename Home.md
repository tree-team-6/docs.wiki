Docs Repo
---

This repo is for storing information for [Boiler Make](https://boilermake.org/)

Please take a look at these other Repos for more information:
* [Project Description](project-description)
* [Sprint Planning](sprint-planning)
* [Project Guidelines](#best-practices)
* [Tech Stack](#tech-stack)

### Best Practices
* Keep Master Clean ( i.e. Do not push breaking changes to master)
* Merge branched into Test. Then merge test into master when a feature is done.
* Issue specific branch names.
    * Branch names should follow pattern: `issue<issue #>-<issue description>` (ex: `issue32-sendPicturesToS3`)
    * For hot fixes branch name should follow pattern: `issueX-<hotfix description>` (ex: `issueX-removeReturn`)
    * Hot fixes are quick changes where the overhead of creating an issue is too much
* Special Branches:
    * Master - Master is reserved for the latest full features only
        * Do *NOT* push breaking changes to `master`
    * Test - area for dev work. Used for working on different features
    * FeatureV# - Used to store previous working features. Where # is the feature number
        * After merging to `master`, `git checkout -b featureV#` to save working versions

### Tech Stack
* Client 
    * [React](https://facebook.github.io/react/)
    * [Redux](http://redux.js.org/)
        * [Redux Ducks](https://github.com/erikras/ducks-modular-redux): Useful pattern for Redux
        * [Flux Standard Actions](https://github.com/acdlite/flux-standard-action): Another useful pattern
    * [React Router](https://reacttraining.com/react-router/web): Useful for page navigation
    * [Socket IO](https://www.npmjs.com/package/socket.io-react): For real time goodness
* Server
    * [NodeJS](https://nodejs.org/dist/latest-v6.x/docs/api/)
    * [ExpressJS](https://expressjs.com/)
    * [SocketIO](https://socket.io/)
    * [MongoDB](https://www.mongodb.com/)
    * [Mongoose](http://mongoosejs.com/)

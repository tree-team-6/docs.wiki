Docs Repo
---

This repo is for storing information for [Boiler Make](https://boilermake.org/)

Please take a look at these other Repos for more information:
* [Project Description](project-description)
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
    * [EmberJS](https://emberjs.com/api/)
    * [AngularJS](https://angular.io/docs/ts/latest/)
    * [Bootstrap4](http://getbootstrap.com/components/)
    * [Google Maps Plugin](https://developers.google.com/maps/documentation/embed/guide)
* Image Server
    * [NodeJS](https://nodejs.org/dist/latest-v6.x/docs/api/)
    * [ExpressJS](https://expressjs.com/en/4x/api.html)
    * [Mongoose](http://mongoosejs.com/docs/guide.html)
    * [Amazon S3 sdk](https://aws.amazon.com/sdk-for-node-js/)
    * [Kafka Driver](https://www.npmjs.com/package/kafka-node)
    * [EXIF Image Data](https://github.com/gomfunkel/node-exif)
* Image DB
    * [MongoDB](https://docs.mongodb.com/)
    * [NoSQL](https://github.com/ramnes/awesome-mongodb)
* Message Queue
    * [Kafka](https://kafka.apache.org/documentation)
* Face Finder
    * [Flask](http://flask.pocoo.org/docs/0.12/)
    * [OpenCV](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html)
        * [Template Matching](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_template_matching/py_template_matching.html)
        * [Face Finding](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_objdetect/py_face_detection/py_face_detection.html)
    * [Python-redis](https://pypi.python.org/pypi/redis)
* Face Store
    * [Redis](https://redis.io/documentation)
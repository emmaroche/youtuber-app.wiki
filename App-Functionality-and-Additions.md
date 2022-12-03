## **Version 1.0 release**

Version 1.0 of the YouTubers-app included the following additions and functionality:

- Added models, controllers, utils and persistence packages and their related Kotlin classes
- Ignored and untracked the build and gradle files 
- Added a skeleton menu to Main.kt
- Added relevant code to the files in utils/persistence packages
- Added fields to Youtuber model and added the associated JUnit tests
- Added basic CRUD to the app in Main.kt and YoutuberAPI and added the associated JUnit tests

## **Version 2.0 release**

Version 2.0 of the YouTubers-app included the following additions and functionality:

- Added a new kotlin class called Video in the models package and the associated JUnit tests for this
- Added user validation for some of the field inputs for Youtuber and Video models and the associated JUnit tests for this
- Added an option for a user to add a Youtuber to a favourites collection and the associated JUnit tests for this
- Added new listing for the Youtuber collection and the associated JUnit tests for this
  - Listing methods added; list favourite and non-favourite youtubers, list youtubers from highest-lowest subs  and list youtubers from oldest-newest channels
- Added new counting methods (for the Youtuber collection and the associated JUnit tests for this
   - Counting methods added; numberOfYoutubers, numberOfNonFavouriteYoutubers, numberOfFavouriteYoutubers and numberOfNotesBySubCount
- Added new searching methods for the Youtuber collection and the associated JUnit tests for this
  - Searching methods added; search for youtubers by channel name and subscriber count

## **Version 3.0 release**

Version 3.0 of the YouTubers-app included the following additions and functionality:

- Added an option for a user to mark a video as watched and the associated JUnit tests for this
- Added new listing for the Video collection and the associated JUnit tests for this
   - Listing methods added; list watched videos
- Added new counting methods for the Video collection and the associated JUnit tests for this
   - Counting methods added; numberOfWatchedVideos
- Added new searching methods for the Youtuber collection and the associated JUnit tests for this
   - Searching methods added; search for videos by title and categories
- Added a welcome screen (this is the first screen that appears when the app is started up, it then brings the user to the main menu once a number key is pressed)
- Added an app information screen as an option in the main menu

## **Version 4.0 release**

Version 4.0 of the YouTubers-app included the following additions and functionality:

- The user interface of the app was improved
- Dokka and KDoc was added to the app via Gradle
- A jacoco plugin was added to Gradle to generate a website of the code coverage report in the build folder.
- A Jar file was generated and ran from the terminal via Gradle
- ktlint was added for linting the Youtuber-app code to check for the programmatic and stylistic errors that occurred throughout the app
- Gradle logging support was added


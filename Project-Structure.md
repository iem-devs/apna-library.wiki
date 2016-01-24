The app directory structure is as follows : 

```
.
|-- app
|   |-- build
|   |-- build.gradle              // gradle file to store the app dependencies
|   |-- proguard-rules.pro        // proguard rules file
|   `-- src
|       |-- androidTest
|       |   `-- java
|       |       `-- io
|       |           `-- iemdevs
|       |               `-- apnalibrary
|       |                   `-- ApplicationTest.java   // testing code
|       `-- main
|           |-- AndroidManifest.xml      // android manifest
|           |-- java
|           |   `-- io
|           |       `-- iemdevs
|           |           `-- apnalibrary
|           |               |-- apis              // folder to store server interaction files 
|           |               |   `-- ApiClient.java     // API Client file
|           |               |-- LibraryApplication.java  // main application file. used to initialize stuff
|           |               |-- managers                 // folder to store managers
|           |               |   `-- LibraryManager.java
|           |               |-- models                   // folder to store models & events
|           |               |   |-- books
|           |               |   |   `-- BookModel.java
|           |               |   `-- events               // event models for event bus
|           |               |-- ui                       // folder to store UI java files
|           |               |   |-- activities           // activities
|           |               |   |   `-- LibraryActivity.java
|           |               |   |-- adapters             // adapters - recyclerviews, viewpagers, etc
|           |               |   |   |-- LibraryListAdapter.java
|           |               |   |   `-- ViewPagerAdapter.java
|           |               |   `-- fragments            // fragments
|           |               |       |-- ExploreFragment.java
|           |               |       |-- MyBooksFragment.java
|           |               |       `-- UpdatesFragment.java
|           |               `-- utils                    // folder to store utility files
|           |                   `-- Config.java
|           `-- res                                      // folder to store resources
|               |-- drawable                            // folder to store drawable image files
|               |-- drawable-hdpi
|               |-- drawable-ldpi
|               |-- drawable-mdpi
|               |-- drawable-tvdpi
|               |-- drawable-xhdpi
|               |-- drawable-xxhdpi
|               |-- drawable-xxxhdpi
|               |-- layout                             // folder to store layouts
|               |   |-- activity_library.xml
|               |   |-- fragment_books.xml
|               |   |-- fragment_explore.xml
|               |   |-- fragment_updates.xml
|               |   `-- toolbar.xml
|               |-- menu                               // folder to store menu layouts
|               |   `-- menu_library.xml
|               |-- mipmap-hdpi
|               |-- mipmap-mdpi                        // folder to store launcher icons
|               |   `-- ic_launcher.png
|               |-- mipmap-xhdpi
|               |-- mipmap-xxhdpi
|               |-- values                             // folder to store colors, strings, styles & dimensions
|               |   |-- colors.xml
|               |   |-- dimens.xml
|               |   |-- strings.xml
|               |   `-- styles.xml
|               `-- values-w820dp
|-- build
|-- build.gradle
|-- CONTRIBUTING.md
|-- gradle
|-- gradle.properties
|-- gradlew
|-- gradlew.bat
|-- LICENSE.txt
|-- local.properties
|-- README.md
`-- settings.gradle
```
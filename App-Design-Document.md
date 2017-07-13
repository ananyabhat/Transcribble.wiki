## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
*To transcribe recordings for users so they don’t have to do it themselves.

#### Audience
* Journalists
* Students
* Anyone who would have lots of recordings to transcribe?

#### Experience
* As a normal user, I want to be able to upload a recording and have it be converted to text. 
* As a power user, I want to be able to upload multiple recordings a day, save those transcriptions, and share those transcriptions to my coworkers.

[Back to top ^](#)

---

### Technical

#### Screens
* Opening screen - login screen
* Create username screen - shows an editable text field where user can create username
* Saved screen - shows a list of saved transcriptions/recordings (has a plus button at the top to add new transcription)--> if saved screen is empty, plus button shows a tutorial on how to upload from voice memos
* Transcription screen - (activated when you click on a recording in the saved screen) shows transcription in an editable text field along with audio playback at the top (also has share and save buttons at top) and a transcribe button at the bottom

#### External services
* Apple’s Speech framework
#### Views, View Controllers, and other Classes
* Views
  * Login view
  * Create Username view
  * SavedListTable view
  * DisplayTranscription view
  * Upload info view

* View Controllers
  * Login View Controller
  * CreateUsername View Controller
  * SavedListTable View Controller
  * DisplayTranscription View Controller

* Other Classes
  * SavedListTableViewCell.swift
  * UserService

#### Data models
* Firebase
* User.swift


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* Day 1
  * create all views and view controllers and organize them in groups - 20 min
  * create table view for saved transcriptions - 2 hours
  * work on UI for saved transcriptions view - 1 hour
  * implement FireBase - 1 hour
  * work on UI for FireBase login - 1 hour

* Day 2
  * Finish implementing FireBase - 1 hour
  * Create upload feature and get recording to store in firebase - 4 hours 


* Day 3
  * work on UI for record view - 1 hour
  * Implement Speech framework - 1 hour
  * create convert feature - 3 hours

* Day 4
  * Create a loading/progress bar for Convert View - 1.5 hour
  * work on UI for convert view - 1 hour
  * Set up logic for DisplayTranscription view (using Firebase) - 3 hour
 
* Day 5
  * Work on UI for DisplayTranscription view - 1 hour
  * Create audio playback feature - 3 hours

#### Week 2
_finishing a usable build_
* Day 1 
  * Implement audio playback into DisplayNewTranscription view (mostly UI) - 1 hour
  * Create save feature - 1 hour
  * Create share feature - 3 hours
 
* Day 2 
  * Finish UI for DisplayNewTranscription view - 2 hour
  * Polish app's UI Design

* Day 3 
  * Test app and fix bugs
  
* Day 4 
  * Test app and fix bugs

* Day 5 
  * Test app and fix bugs

*(last 3 days act as a buffer in case any feature takes longer than expected) 

#### Week 3
* work on group app
* polish ui design on individual app if needed

#### Week 4
* work on group app

#### Week 5
_starting the polish_
* work on group app

#### Week 6
_submitting to the App Store_
* group app
* work on app icons for individual

[Back to top ^](#)



# Implementation of project requirements.

* [Live Demo](https://youtu.be/jvdVvgtJWCQ)
* [User stories](https://github.com/tavi22/Clothes-Resell/wiki/User-Stories)  
* [Backlog](https://trello.com/b/7KaIS3LS/proiect-mds)
* [UML Diagram](https://tinyurl.com/mvdv29kk)
* Branch creation, merge and rebase can all be seen on the main [Github page](https://github.com/tavi22/Reseller) of the project
* Bug reporting and bug solving is present on the [Trello page](https://trello.com/b/7KaIS3LS/proiect-mds), under the Bugs/Solved Bugs segments
* Since the project is done in Android Studio, we used their default build tool, Gradle
* Refactoring/Code standards: packing and structuring according to the design patterns chosen
* In the design patterns department we worked with the following:
  * Adapter (Structural Pattern) - sort of a connector between two incompatible interfaces (use case: chat profiles, list profiles, post item etc.)
  * Observer (Behavioural Pattern) - listens for changes and notifies dependants when something happens (use case: likes/follow/notifications)
  * Model-View-Controller (Architectural Design) - very common android programming pattern, it splits the code into 3 pieces: model (data classes like user, post etc.), view (the xml visual files) and controller (the part that connects model and view - Activity/Fragment)
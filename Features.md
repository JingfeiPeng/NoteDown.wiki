### Requirements

#### Baseline features
* Launches and exits cleanly
* Easy to navigate and discover new features
* Display a list of text notes
* The list is sorted (based on criteria that you decide)
* Can create, edit, delete notes
* Notes can be saved
* Data is saved and never lost 
* Service is built and supports remote saving of note data.

#### Main functional features
* The ability to switch between multiple notes/documents, and have structured file folders
* Calendar view and open file from calendar
* Insert image and display in markdown
* Markdown display and text customization (bold, italic, underline, strikethrough)
* Different Code block syntax highlighting in markdown
* Multi-theme support
* Data stored both locally and remotely and kept in sync. Will work offline.
* Multi-platform support, Windows and macOS

#### Non-Functional Requirements
* Save note operation should not take longer than 2 seconds. 
  We measured the time for save file operation and it took only milliseconds 
* Application boot up should not take more than 4 seconds (Reading local files/folders)
  We measured the bootup time and it took only milliseconds 
* When rendering the markdown output, the user should still be able to edit notes, the application should not be non-responsive for more than 0.5s (multi-threading)
  We checked that users can still write notes when markdown is refreshing
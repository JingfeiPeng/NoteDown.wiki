For our front-end application, we used a layered architecture. The updated diagram is as follows: 
![Arch & design](https://github.com/JingfeiPeng/NoteDown/blob/master/arch&design.png?raw=true)
We divide our classes into 4 layers, a presentation layer for the UI, a business layer for business logic, a persistence layer for managing files, and a database layer for storing the actual files. This architecture support all of our requirements and have a strong separation of concerns. Since we have the note files saved locally, the existence of a persistence layer for object-relational mapping.

Compared to the diagram we initially started with, the  current diagram remained mostly the same, with the exception that we used json files to store note meta info instead of using a SQL database

**Design patterns & justifications**
*  We used the Singleton desgin pattern for File I/O and our database classes to avoid creating duplicated file I/O or database instance.
* We used the Command desgin pattern to map key bindings and user logic to code logic, because it can easily encapsulate all user triggered actions
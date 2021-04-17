**# NoteApp** Describe how the web server implements that Restful API.

## SprintBoot NoteApp
NoteApp will be Embedded Web Server Deployment.
Maven build
Spring Boot starter web dependencies:
<dependency> 
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-web</artifactId>
 </dependency>

User opens the web Browser then List of Notes added previosusly will be added to screen.
@RequestMapping(method = RequestMethod.GET, value="/noteapp/getNoteByUserID?UserID=12345&activeFlag=Y")
@ResponseBody
  public List<Note> getoteByUserID() {
  return NoteList.getInstance().getNotelist();
  }
  
User Add Note in the Text Feild and clicks the save button . Note will be added to database.
@RequestMapping(method = RequestMethod.POST, value="/noteapp/saveNoteByUserID")

  @ResponseBody
  public NoteList saveNoteByUserID(@RequestBody Note note) {
       //Note added to database;

        return noteList;
}

User select checkbox to Delete from List provided on Browser and clicks the Delete button . Then list of selected Notes will be deleted from database.
@RequestMapping(method = RequestMethod.DELETE, value="/noteapp/deleteNoteByNoteID/{noteID}")
@ResponseBody
public String deleteNoteByNoteID(@PathVariable("noteID") String noteID) { 
    return NoteList.getInstance().deleteNote(noteID);
}


User select all Note to Delete from List provided on Browser and clicks the Delete button . Notes will be deleted from database.
@RequestMapping(method = RequestMethod.DELETE, value="/noteapp/deleteNoteByUserID/{userID}")
@ResponseBody
public String deleteNoteByUserID(@PathVariable("userID") String userID) { 
    return NoteList.getInstance().deleteNote(userID);
}

DataBase Layer:
Note and User information will be saved in sql DB.
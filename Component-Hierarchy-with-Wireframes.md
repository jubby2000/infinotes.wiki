## Functional Component Hierarchy

* `Root`
  * `App`
    * `SideNav`
    * `MainPage`

![Notes page](https://github.com/jubby2000/infinote/blob/master/mocks/wireframes/Notes.png)

## SideNav

* `SideNav`
  * State: `ui[:fullscreen]`
  * Components:
    * `NewNoteButton`
    * `NotesButton`
      * State: `ui[:panel_expanded]`
    * `NotebooksButton`
      * State: `ui[:panel_expanded]`
    * `TagsButton`
      * State: `ui[:panel_expanded]`
    * `SessionButton`
      * State: `session`

## TopNav
* `TopNav`
  * Components: 
    * `NoteActionsList`
      * State: `notes[:id]`
      * `NoteActionItem`
    * `AppActionList`
      * State: `ui[:fullscreen]`
      * `AppActionItem`

## NotesList
* `NotesListContainer`
  * Route: `/#/notes`, `/#/notebooks/:notebookId/notes`, `/#/tags/:tagId/notes`
  * State: `notes`, `notebooks[:id]`, `tags[:id]`
  * Components:
    * `NoteListItems`
      * State: `notes[:id]`
      * `NoteTitle`
      * `LastEdited`
      * `NoteBodySnippet`
      * `NoteHoverActionsList`
        * `NoteHoverActionItem`

## Notes
* `NoteContainer`
  * Route: `/#/notes/:noteId`
  * State: `notes[:id]`
  * Components:
    * `TagList`
      * State: `notes[:tag_ids]`, `tags[:id]`
      * `TagListItem`
    * `TextFormatList`
      * `TextFormatListItem`
    * `FullScreenButton`
      * State: `ui[:full_screen]`
    * `NoteTitle`
    * `NoteBody`

## Notebooks
* `NotebookListContainer`
  * Route: `/#/notebooks`
  * State: `ui[:panel_expanded]`, `notebooks`
  * Components:
    * `NotebookListHeader`
      * `NotebookListTitle`
      * `AddNotebookButton`
    * `NotebookList`
      * State: `notebooks[:id]`
      * `NotebookListItems`
        * `NotebookTitle`
        * `TotalNotes`
          * State: `notebooks[:id][:note_ids]`
        * `NotebookHoverActions`

![Notebooks page](https://github.com/jubby2000/infinote/blob/master/mocks/wireframes/Notebooks.png)

## Tags
* `TagListContainer`
  * Route: `/#/tags`
  * State: `ui[:panel_expanded]`, `tags`
  * Components:
    * `TagListHeader`
      * `TagListTitle`
      * `AddTagButton`
      * `SearchTagsField`
    * `TagListIndex`  
      * `TagListItem`
        * `TagFirstLetter`
        * `TagName`
          * `TagHoverActions`
![Tags page](https://github.com/jubby2000/infinote/blob/master/mocks/wireframes/Tags.png)
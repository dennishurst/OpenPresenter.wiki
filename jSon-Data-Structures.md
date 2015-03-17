Welcome to the OpenPresenter wiki

    Service - Object container for a service, contains
        Act - Acts contain Scenes.
            Scenes - can be Songs, Scenes, or verses



Key Types:
Song
Scene
Verse

Common data for all  structures:

    {  
        "ID": "some unique id for this object",  
        "DataType": "Scene",  
    ...}  

Potential values for DataType are as follows and are used by the HTML client to render the correct view.

    Scene - A scene from the current "play"
    Song - a song
    Verse - Bible verse
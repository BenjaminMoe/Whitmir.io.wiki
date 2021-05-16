This is the page for the Whitmir memory structure. The coding style uses a convention ```this.MEM``` which is accessible from inside the ```Whitmir``` module. No steps have been taken to prevent access to this object from outside the module, but otherwise getter and setter methods should be written to interact with the memory object from outside the module. The structure is given by the code segment below.

```
this.MEM = { 
    tiny : [ Object ],
    config :  [ Object ],
    book : [ Object ],
    activeBook : [ HTML Element ],
    chapter : [ Object ],
    activeChaper : [ HTML Element ]
}
```

Each one of the attributes will be described in its own section below.

### Tiny 

The ```this.MEM.tiny``` stores a reference to the single instance of TinyMCE rich text editor that is used for editing the chapters of each book. This is mostly used for getting and setting the contents of the editor. 

### Config

The config object stores the references to the books in Google Drive, and their category to be rendered in the sidebar. The structure is given by the code snippet below. 

```
{
    id : "1_uLId9FW3iFVaV5zLr2tmnRv4j7On5Lz",
    unsorted : [ List of Books ],
    categories : {
        "gtk.dashgl.com" : [ List of Books ],
        "egl.dashgl.com" : [ List of Books ]
    },
    createdOn : 1619864095715,
    updatedOn : 1619932492633
}
```

The config object, referenced by ```this.MEM.config``` is stringified and saved in Google Drive as ```whitmir.io/config.json```. Any changes to this object will trigger an update to the file on Google Drive, so that the file can be loaded on the next page load to retrieve the state of the application. The ```id``` attribute is used to keep a reference to the file id in Google Drive. The attributes ```createdOn``` and ```updatedOn``` contain a Unix timestamp for when the object was created and last updated. These attributes are redundant as these changes are tracked by the Google Drive API, they are included to make sure to be able to debug if the files have been successfully updated from the application or not. 

The 
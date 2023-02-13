# Usage

The only things you need to configure are in the settings tab! After these are configured, the plugin should work automatically. Read the description of each setting carefully!

# Criteria supported

## Ignored tags

Disables a modified note from linking if it contains a certain tag.

These tags will be recognized if they are in the note's content (#tag anywhere in your note)

or in its frontmatter in the following formats:

```yaml
---
tags: ['#your', '#tags', '#here']

# OR

tags:
    - '#your'
    - '#tags'
    - '#here'
---
```
## Excluded Folders

Disables a modified note from linking if it resides in a certain folder.

These folders should be relative to your vault root directory.

If my vault structure looks like this:

```
Vault Folder (Root)
    Folder 00
        Folder 00.00
            A.md
        Folder 00.10
            B.md
    Folder 10
        Folder 10.10
        Folder 10.20
            C.md
    Folder 20
        Folder 20.10
            D.md
        Folder 20.20
        E.md
```

Using the following exclusion settings: "Folder 00/Folder 00.00, Folder 20/"

Files `A.md`, `D.md`, and `E.md` will not be added to your daily note.


====
if interval is 0, writing to file will only happen on modify event. for performance, it is recommended to use a value of 0 unless you would like a delay greater than 5-10 seconds. otherwise, there will be many unnecessary saves.

data not created by this plugin under the specified heading will be deleted.



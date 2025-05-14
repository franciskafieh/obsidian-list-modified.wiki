## Note

Currently, when you make a change to these exclusions, existing tracked files will not become untracked until they are modified again. In other word, a note is only validated (checked to meet these criteria) when it is modified.

## Excluded Tags

Disables a modified note from linking if it contains a certain tag. These tags can be anywhere in the note's content or frontmatter/properties.

## Excluded Folders

Disables a modified note from linking if it resides in a certain folder.

These folders should be relative to your vault root directory.

If your vault structure were to look like this:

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


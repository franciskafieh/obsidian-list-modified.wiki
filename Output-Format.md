## Output Format

Here is a list of format templates you may use:

- `[[path]]` => **path/to/file.md**
- `[[link]]` => **\[\[[Link to Your Note]()\]\]**
- `[[name]]` => **File Name**
- `[[tags]]` => **#list, #of, #tags** (looks for tags in note content and properties/frontmatter)
- `[[ctime]]` => time a file was created, e.g. **3:07 PM** (time format configurable in settings)
- `[[mtime]]` => time a file was last modified, e.g. **3:07 PM** (time format configurable in settings)

**NOTE:** For deleted files, only the ``[[path]]`` template is available. ``[[link]]`` and ``[[name]]`` will be replaced with ``[[path]``. All other templates will be removed.
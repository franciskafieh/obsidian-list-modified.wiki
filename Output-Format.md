## Output Format

Here is a list of format templates you may use:

- `[[path]]` => **path/to/file.md**
- `[[link]]` => **\[\[[Link to Your Note]()\]\]**
- `[[name]]` => **File Name**
- `[[tags]]` => **#list, #of, #tags** (looks for tags in note content and properties/frontmatter)
- `[[ctime]]` => time a file was created, e.g. **3:07 PM** (time format configurable in settings)
- `[[mtime]]` => time a file was last modified, e.g. **3:07 PM** (time format configurable in settings)

**You may also use templates from the frontmatter/properties** of a file by prefixing the property with `f.`.

E.g. if you have a custom property for your own ctime, use `[[f.ctime]]`. If you have a property called "done", use `[[f.done]]`.

**NOTE:** For deleted files, only the ``[[path]]`` template is available. ``[[link]]`` and ``[[name]]`` will be replaced with ``[[path]``. All other templates will be removed. This is due to a current limitation with the plugin regarding files which no longer exist. If you need a workaround for this, please leave a comment in [#100](https://github.com/franciskafieh/obsidian-list-modified/issues/100).
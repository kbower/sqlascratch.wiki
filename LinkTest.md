## Intro

Go [below](#technologystack)

Here is a bunch of text
```python
    def _wikitag_formatter(self, match, fullmatch):
        title = fullmatch.group('wikilinktitle')
        if ' ' in title:
            title, text = title.split(' ', 1)
        else:
            text = None
        title = title.split('/')[-1]
        return self._wikilink(title, text)

    def _wikilink(self, wikititle, text=None, anchor=None):
        if wikititle in skipped_wikis:
            if not text:
                text = wikititle
            return u"[%s](https://trac.retailarchitects.com/trac/wiki/%s)" % \
                (text, wikititle)
        if text:
            retval = u"[[%s|%s]]" % (text, wikititle)
        else:
            retval = u"[[%s]]" % wikititle
        if anchor:
```
## Section Two

MOre text.

More Code
```python
    def _image_formatter(self, match, fullmatch):
        imagefn = fullmatch.group('imagefn').split(",", 1)[0].strip()
        return u"![{0}](tracattachments/{1}/{0})"\
            .format(imagefn, currentwiki)

    def _svn_rev(self, match, revision):
        if _gitpath:
            git_commit = self.git_commit_from_svn_rev(revision)
            if git_commit:
                # [r1233](../commit/1458f373a79e332c7ad81caa3ea3b6a63f588be1)
                if match[0] == '[' and match[-1] == ']':
                    match = match[1:-1]
                return u"[%s](../commit/%s)" % (match, git_commit)
        return match
```

## <a name="technologystack"></a> 1.0 Technology Stack

more
text
```python
    def git_commit_from_svn_rev(self, svn_rev):
        if svn_rev in _svn_cache:
            return _svn_cache[svn_rev]
        # Find git commit for svn revision
        val = self._command_from_trunk([
            'git',
            'log',
            '--no-color',
            '--pretty=format:%H',
            '--grep=git-svn-id: .*trunk@%s ' % svn_rev])[0] or None
        _svn_cache[svn_rev] = val
        return val

    def _command_from_trunk(self, cmd):
        os.chdir(_gitpath)
        from subprocess import Popen, PIPE
        return Popen(cmd, stdout=PIPE, stderr=PIPE).communicate()        

    def _indirect_tag_handler(self, match, tag):
        """Handle binary inline style tags (indirect way, 0.12)"""
        if self.tag_open_p(tag):
            return self.close_tag(tag)
        else:
            return self.open_tag(tag)
```
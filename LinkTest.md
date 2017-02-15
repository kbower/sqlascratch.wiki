## Intro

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

## <a name="technologystack"></a> 1.0 Technology Stack

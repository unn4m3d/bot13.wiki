PluginAPI
==
At the moment (v 1.6B), it cannot called as API, but it will be expanded into set of functions that can be called 'API'<br>

It adds only 2 new functions : `papiinit` and `loadfile(f)`. All this functions are internal and called only in bot13's core

Plugin structure
--
Recommended plugin structure is<br>
~~~~~~
def func1(aaa,bbb)
...
end
...
def onload
...
end

onload
~~~~~~
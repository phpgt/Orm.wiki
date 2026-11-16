The original design notes centred on PHP 8.4's lazy objects: a typed relation can remain unloaded until we access its data, avoiding eager traversal of cyclic object graphs.

That approach is now implemented for entity references and collections. The practical guide is at [[Relations and collections]], and the remaining work is listed in [[Current limitations]].

For the PHP feature itself, see the [PHP manual on lazy objects](https://www.php.net/manual/en/language.oop5.lazy-objects.php).

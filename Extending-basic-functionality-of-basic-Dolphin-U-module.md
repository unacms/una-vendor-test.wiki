After installation this module has no any functionality in user side and only one simple setting in studio, let's add something to it.

It's better to have a look at [Dolphin U module structure](https://github.com/boonex/dolphin/wiki/Directories-structure#module-structure) before proceeding further.


## Page creation

Almost every visible page in user side consists of blocks which can be arranged in studio. Every block on the page is of particular type, for now the following page block types are available:

- **raw:** HTML block
- **html:** HTML block
- **lang:** translatable language string
- **image:** just an image
- **rss:** RSS block
- **menu:** menu block
- **service:** service block 

All types of blocks are pretty easy to add via Studio page builder, except **service** block, which require some functionality from backend, this is actually service call to a module to get some content.

We have the following service method available in our module:

```php
function serviceTest () 
{
    return str_repeat(_t('_vnd_test_phrase'), getParam('vnd_test_repeat_times'));
}
```

It just displays language string the number of times specified in module settings, by default 3 times. We will use it to add service block to newly created page.




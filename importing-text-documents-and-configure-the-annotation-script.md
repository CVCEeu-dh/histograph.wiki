Importing documents involves 5 steps

  1. prepare a csv file, tab separated that contains the list of documents metadata
  2. configure the settings.js by adjusting annotation parameters
  3. execute the import script
  4. execute the discover script

## 1. Create the csv file
An [example of csv file](https://github.com/CVCEeu-dh/histograph.wiki.git) is available on the repo.
The special column headers `title_*`, `caption_*` and `url_*` are used to deal with different languages, along with the field `languages`. For instance, if you have a bilingual document in english and french, make sure that:
 1. the related `languages` field contains the available languages, separated by a comma: `en,fr`
 2. the fields `title_en`, `title_fr`,`caption_en`, `caption_fr`, `url_en`, `url_fr` are present

Histograph uses the column headers to check the validity of the csv file: please make sure that all the column headers specified in the example are required and that `title_*`, `caption_*` and `url_*` columns are set for every language.

2. Adjusting settings.js
Each `url_*` field must contain a *relative* path: Histograph looks for that file under the path specified in settings.js

```
  paths: {
    media: '/path/to/media/items',
    txt:   '/path/to/txt/items',
    ...
  },
```

So, if the `url_en` value for our `first_document.txt` is `test/first_document.txt`, histograph expects to find the text file in this position:

```
/path/to
├── media/  
└── txt/
    └──test/first_document.txt
```
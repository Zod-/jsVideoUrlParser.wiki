#### Supported media types:
* `'video'`: Regular videos.

#### Supported url formats:
* `'long'`(default): Regular urls.
* `'embed'`: Embedded urls.

#### Creating urls with different media types:

| mediaType/formats| long | embed |
| ------------- | :--: | :--: |
| **video** | ✓  | ✓  |

#### Parsing Examples:
```javascript
> urlParser.parse('https://coub.com/view/by7sm');
> urlParser.parse('//coub.com/embed/by7sm');
{ 
    mediaType: 'video',
    id: 'by7sm',
    provider: 'coub' 
}
```

#### Creation Examples:
```javascript
> urlParser.create({
    videoInfo: {
      provider: 'coub',
      id: 'by7sm',
      mediaType: 'video'
    },
    format: <format>
  })
'long': 'https://coub.com/view/by7sm'
'embed': '//coub.com/embed/by7sm'
```
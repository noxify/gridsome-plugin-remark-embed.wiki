| Name             | Type     | Description                               | Allowed Values                                                                        | Default                                         |
|------------------|----------|-------------------------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------|
| enabledProviders | `array`  | Defines which embed providers are enabled | `Youtube`, `Twitter`, `Gist`, `Codepen`, `Soundcloud`, `JSFiddle`, `Giphy`, `Spotify` | `[]`                                            |
| Youtube          | `Object` | Configuration for Provider: Youtube       | see [YouTube configuration](#youtube)                                                 | see [YouTube configuration](#youtube)           |
| Twitter          | `Object` | Configuration for Provider: Twitter       | see [Twitter configuration](#twitter)                                                 | see [Twitter configuration](#twitter)           |
| Gist             | `Object` | Configuration for Provider: Gist          | see [Gist configuration](#gist)                                                       | see [Gist configuration](#gist)                 |
| Codepen          | `Object` | Configuration for Provider: Codepen       | see [Codepen configuration](#codepen)                                                 | see [Codepen configuration](#codepen)           |
| Soundcloud       | `Object` | Configuration for Provider: Soundcloud    | see [Soundcloud configuration](#soundcloud)                                           | see [Soundcloud configuration](#soundcloud)     |
| JSFiddle         | `Object` | Configuration for Provider: JSFiddle      | see [JSFiddle configuration](#jsfiddle)                                               | see [JSFiddle configuration](#jsfiddle)         |
| Giphy            | `Object` | Configuration for Provider: Giphy         | see [Giphy configuration](#giphy)                                                     | see [Giphy configuration](#giphy)               |
| Spotify          | `Object` | Configuration for Provider: Spotify       | see [Spotify configuration](#spotify)                                                 | see [Spotify configuration](#spotify)           |
| Vimeo            | `Object` | Configuration for Provider: Vimeo         | see [Vimeo configuration](#vimeo)                                                     | see [Vimeo configuration](#vimeo)               |

## Custom Provider Template

You can overwrite the default provider template.
Just add the `template` property with the path to the `.hbs` template inside your provider config.

```js
remark: {
  plugins: [
    [ '@noxify/gridsome-plugin-remark-embed', {
        'enabledProviders' : ['Youtube', 'Twitter', 'Gist'],
        'Youtube' : {
            template: './src/providerTemplates/Youtube.hbs',
        },
        
    }]
  ]
}
```

> Behind the scenes, we're using `path.resolve()` to get the absolute path 
> the example path is based on your project route
> like the baseDir from the `@gridsome/source-filesystem`
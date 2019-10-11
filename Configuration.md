## ![](https://cdn3.iconfinder.com/data/icons/freeapplication/png/24x24/Wrench.png) Different types of configuration options ![](https://cdn0.iconfinder.com/data/icons/ikooni-outline-free-basic/128/free-14-24.png)
There are 3 different places where configuration options can be found:
1. The **global config**, which is the [`_config.yml`](https://hexo.io/docs/configuration.html) file located in the project root directory.
2. The **theme config** located in [`/theme/gradient/_config.yml`](https://github.com/RandomAdversary/Gradient/blob/master/_config.yml)
3. Different [**front matter**](https://hexo.io/docs/front-matter.html) variables, which can be configured individually for each post.



## ![](https://cdn2.iconfinder.com/data/icons/ios-7-icons/50/down3-24.png) Configuration options
Listed bellow are configuration options for the common site/theme features.

### Site title

The site title can be set by changing the `title` property in the global config.

### Menu 

The menu can be configured in the theme config.

Example:
```yaml
menu:
  Home: /
  🗂️Archives: /archives
  Hexo: https://hexo.io/
```
### Footer
The footer is a list of [font awesome](https://fontawesome.com/) icons and can be configured in the theme config.

Example:
```yaml
footer_icons:
  'Hexo.io':
    url: 'https://hexo.io/'
    class: 'fas fa-home'
  '@hexojs':
    url: 'https://twitter.com/hexojs'
    class: 'fab fa-twitter'
  'Report issue':
    url: 'https://github.com/RandomAdversary/Gradient/issues'
    class: 'fas fa-bug'
```

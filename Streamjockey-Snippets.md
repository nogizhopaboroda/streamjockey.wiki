# Mixcloud

```js
"mixcloud.com": {
    "play": function(){
      document.querySelector('.player-control').click();
      return 'play';
    },
    "pause": function(){
      document.querySelector('.player-control').click();
      return 'pause';
    },
    "is_playing": function(){
      return document
            .querySelector('.player-control')
            .classList
            .contains('pause-state');
    }
  }
```
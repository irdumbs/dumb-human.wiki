The core functionality of the bot doesn't do too much, but it is an extensible bot and lets you add extra functionality and features to your bot easily.

### Example

    plugins/
      |- hello/
          |- index.js
          |- package.json

##### index.js

```js
export default function (dh) {
  dh
    .command('hello [target]', 'Says hello to given target user')
    .action(function (args, callback) {
        this.say(this.issuer, 'says hello to', this.findUser(args.target))
        callback()
    })

  dh
    .match(/^@?dumb:? (.+)/i)
    .action(function (args, callback) {
      this.whisper(this.issuer, `I'm sorry, I only respond to ${this.name}`)
      callback()
    })
}
```

Plugins should export a function. The `dh` argument is an instance of the bot. If you need extra utility functions to help you around, you can use the [`dh-util`](#) module.
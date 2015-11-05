Plugins lets you add extra functionality and features to your bot easily. You can use plugins to add your own commands, make mini-games and what your heart desires.

### Example

    plugins/
      |- hello/
          |- index.js
          |- package.json

##### index.js

    export default function (dh) {
      dh
        .command('hello [target]', 'Says hello to given target user')
        .action(function (args, callback) {
            this.say(this.issuer, 'says hello to', this.findUser(args.target))
            callback()
        })
    }

Plugins should export a function by default, which will be executed when the plugin is loaded.
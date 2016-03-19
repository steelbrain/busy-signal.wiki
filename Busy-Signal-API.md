Busy Signal API allows you to tell the user you are doing something in your package

#### API

```js
// The class exposed via the API
class Registry {
  create(): Provider
}

class Provider {
  add(title: string, priority: number = 100)
  remove(title: stirng)
  clear()
  dispose()
}
```

#### Defining a provider

You'll need to add this in your `package.json`

```js
"consumedServices": {
  "busy-signal": {
    "versions": {
      "1.0.0": "consumeSignal"
    }
  }
},
```

Your package's `consumeSignal` function will be called with `Registry`. Here's an example package using the signal API to show/hide the signal every 5 seconds

```js
'use babel'

import { CompositeDisposable } from 'atom'

module.exports = {
  activate() {
    this.subscriptions = new CompositeDisposable()
    this.interval = null
  },
  consumeSignal(registry) {
    const provider = registry.create()
    this.subscriptions.add(provider)

    let isShown = false
    this.interval = setInterval(function() {
      if (isShown) {
        provider.clear()
      } else {
        provider.add('Building project')
        provider.add('Linter(s) executing on: main.js')
      }
      isShown = !isShown
    }, 5000)
  },
  deactivate() {
    this.subscriptions.dispose()
    clearInterval(this.interval)
  }
}
```

The above package produces this ![Screenshot](https://cloud.githubusercontent.com/assets/4278113/13898596/6fb0638c-ed93-11e5-9ccb-bdc8f3dd7528.png)
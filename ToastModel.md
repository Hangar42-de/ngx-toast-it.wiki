### `enum ToastType`
can hold either one of the following values 
* `success`
* `info`
* `warning`
* `error`

### `enum ToastPosition`
can hold either one of the following values 
* `topLeft`
* `topRight`
* `bottomLeft`
* `bottomRight`

### `class ToastConfig`
* `position: ToastPosition` : optional - defines in which corner [Toasts](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent) will appear.

* `groupingThreshold: number` : optional - defines at which amount of similar displayed [Toasts](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent) the will get grouped

### `class Toast`
* `type: ToastType` - defines the color of the [Toast](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent) depending on the ToastType value

* `heading: string` - defines the heading of the [Toast](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent)

* `subheading: string` - optional - defines the subheading of the [Toast](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent) (displayed right next to the title)

* `message: string` - defines the message of the [Toast](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent)

* `timeout: number` - preset: 5 - defines the amount of time (seconds) a [Toast](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent) will last - 0 stands for infinity
The Toast Component is the representation of a single Toast

### Communication
The Toast Component only communicates in HTML using `@Input()` and `@Output`
* `@Input() toast: Toast;` - defines the Toast using a [ToastObject](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastModel).
* `@Input() toastCount: number;` - when set it makes the toast show as ToastGroup with a ToastCount on its right top corner.
* `@Output() destroyEmitter: EventEmitter();` - sends a Request to the Parent ([ToastContainerComponent](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastContainerComponent)) that it should delete the Toast.

### Functionality
* On creation: the ToastComponent starts a timer (if defined in [ToastObject](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastModel)) sending a destroyEvent on destroyEmitter if finished.
* On click: the ToastComponent sends a destroyEvent on destroyEmitter.
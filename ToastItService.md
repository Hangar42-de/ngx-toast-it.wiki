### Description
The ToastItService is the api of the plugin.
Each interaction with the plugin should happen by using the ToastItService.

### API
`createToast(toast: Toast)`  enables you to create a Toast by passing a ToastObject

`deleteToast(id: number)` !NOT IMPLEMENTED YET! clears a specific toast by id

`resetToasts()`  !NOT IMPLEMENTED YET! clears all current present toasts

### Communication
The ToastItService holds two Observables to communicate with the [ToastContainerComponent](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastContainerComponent)

`public activeToasts$ = new Subject<Toast>();`

`public activeConfig$ = new Subject<ToastConfig>();`
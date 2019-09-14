### Description
The ToastItService is the api of the plugin.
Each interaction with the plugin should happen by using the ToastItService.

### API
* `public setConfig(config: ToastConfig)` : enables you to update the [ToastConfig](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastModel) of the Plugin

* `public createToast(toast: Toast)` : enables you to create a Toast by passing a [ToastObject](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastModel)

* `public deleteToast(id: number)` : !NOT IMPLEMENTED YET! clears a specific toast by id

* `public resetToasts()` : !NOT IMPLEMENTED YET! clears all current present toasts

### Communication
The ToastItService holds two Observables to communicate with the [ToastContainerComponent](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastContainerComponent)

* `public activeToasts$ = new Subject<Toast>();` : Sends new Toasts to the [ToastContainerComponent](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastContainerComponent)

* `public activeConfig$ = new Subject<ToastConfig>();` : Sends a new Config to the [ToastContainerComponent](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastContainerComponent)
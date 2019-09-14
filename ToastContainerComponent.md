The ToastContainerComponent is the connection between the [ToastItService](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastItService) and the final [ToastComponent](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent)


holds the source of truth

### Communication
The ToastContainerComponent subscribes to the `activeConfig$` and the `activeToasts$` Observable of the [ToastItService](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastItService)
* on update of `activeToasts$` it adds the Toast to its own `this.activeToasts$` Observable
* on updating `activeConfig$` it updates its `this.config`

### Functionality
The ToastContainerComponent instances the [Toast](https://github.com/Hangar42-de/ngx-toast-it/wiki/ToastComponent)
 by using *ngFor on its `this.activeToasts$` this means `this.activeToasts$` is the single source of truth for all existing Toasts. All operations on Toasts like creating or deleting will be done by the ToastContainerComponent.
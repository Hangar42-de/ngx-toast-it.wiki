The ProgressBarComponent is an individual Component and maybe will be its own library in future.

### Usage
It can be used easily in any component - you just need to provide one of the following inputs.
* `@Input() progress: number;` : if you have the current percentage and want to control it from outside the component just deliver the current percentage at this input and the progressBar will follow up. 
* `@Input() duration: number;` : if you just want a progress bar that runs for a specific timerange, just deliver the amount of **Seconds** to this input and the progressBar will process for you.
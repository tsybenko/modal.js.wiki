Triggers - are a DOM elements bound with any DOM event type that will invoke toggle method of **Modal** instance when event happen.

## Usage example
```JS
let mw = new Modal(el, options);
mw.addTigger(document.getElementById('#trigger', 'click'));
```

## Interface
```TS
interface Trigger {
  element: HTMLElement,
  eventType: string
}
```
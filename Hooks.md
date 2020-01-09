Hooks - are the methods of Modal instance will invoke function that passed as argument.

***

## Declared hooks
> \* - will be deprecated

|#|Name|Description|
|---|---|---|
|1.|**beforeOpen**|Before open|
|2|**onOpen**|**\*** After "beforeOpen"|
|3.|**opened**|Opened|
|4.|**beforeClose**|Before close|
|5|**onClose**|**\*** After "beforeClose"|
|6.|**closed**|Closed|

## Examples

```JS
const mw = new Modal(el, options)
mw.beforeOpen(function(event) {
  console.log(event);
});
```

***

```JS
const consoleLogger = function(event) {
  console.log(event);
};

const mw = new Modal(el, options)
mw.beforeOpen(consoleLogger);
mw.onOpen(consoleLogger);
mw.opened(consoleLogger);
```
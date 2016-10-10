#The Mdl Dialogs

##TL;DR

Insert the `dialog-outlet` element as the last child of the `body` element and start using the imperative and declarative dialogs.

```html
<html>
  <head>...</head>
  <body>
    <app-root>...</app-root>
    <dialog-outlet></dialog-outlet>
  </body>
</html>
```

##Prerequisites
The dialog implementation did not touch the dom directly (for example `document.body.appendChild` or something like this)! To got this working every dialog needs an instance of a `ViewContainerRef` where the dialog dom can be attached to. There are different ways how you can provide an instance of a `ViewContainerRef`:
* place the component `dialog-outlet` next to the body element of your html file (as seen above)
* place the component `dialog-outlet` anywhere as a child of your root-app element. But be aware that the dialogs and the dialog backdrop may not cover your whole html page and the z-index may not work.
* If you already have an instance of a `ViewContainerRef` you can inject the `MdlDialogOutletService` and call `setDefaultViewContainerRef` to tell the dialogs where they should be attached.

If you are using the `showCustomDialog` function of the `MdlDialogService` make sure that the `Component` you are use is defined as an `EntryComponent`. This means it must be part of the `entryComponents`property of an `NgModule` 

##Imperative Usage
Imperative usage means that you are using the `MdlDialogService`and create your dialogs from your TypeScript code. There are some built-in Dialogs which can be used by a simple API:

###Alert

```TypeScript
let result = this.dialogService.alert('This is a simple Alert');
result.subscribe( () => console.log('alert closed') );
```

The complete function signature is:

```TypeScript
alert(alertMessage: string, okText = 'Ok', title?: string): Observable<void>
```
An `Alert` is always displayed as a modal dialog. The `alertMessage` can be a simple text or html. As you can see the title is optional.

###Confirm

```TypeScript
let result = this.dialogService.confirm('Would you like a mug of coffee?', 'No', 'Yes');
    result.subscribe( () => {
        console.log('confirmed');
      },
      (err: any) => {
        console.log('declined');
      }
    );
````
The complete function signature is:

```TypeScript
  public confirm(question: string, declineText = 'Cancel', confirmText = 'Ok'): Observable<void>
```

A `Confirm`is always displayed as a modal dialog. The `question` can be a simple text or html.


###Dialog with actions
The `Alert` and `Confirm` dialog are just a special case of a more general prebuilt dialog:

```TypeScript
let pDialog = this.dialogService.showDialog({
      title: 'Your choice?',
      message: 'What drink do you prefer to your meal?',
      actions: [
        {
          handler: () => { console.log('Coke'); },
          text: 'One Coke' ,
          isClosingAction: true
        },
        {
          handler: () => { console.log('Vine'); },
          text: 'A bottle of vine'
        },
        {
          handler: () => { console.log('Beer'); },
          text: 'A pint of beer'
        }
      ],
      fullWidthAction: true,
      isModal: false
    });
    pDialog.then( (dialogReference) => console.log('dialog visible', dialogReference) );
```

The complete function signature is:
```TypeScript
 showDialog(config: IMdlSimpleDialogConfiguration): Promise<MdlDialogReference> 
```

 The parameter of the `showDialog` function is an instance of the `IMdlSimpleDialogConfiguration` interface. If the dialog is shown the promise get`s resolved with a reference to the dialog. You can use this reference to hide the dialog or to get informed if the dialog has been closed.

###Custom Dialog

- providers

##Declarative Usage

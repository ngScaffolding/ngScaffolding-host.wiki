Once you have created your custom module to implement your code you then need to create a custom component to hold your business logic.

This walk through will first create a static component that can be loaded via the standard menuItem Router combination. Also can be hosted as a dashboard widget.

Starting in a command prompt, change directory to your host application files.

1. Change directory to your custom module.

`cd src/modules/myCustomModule`

2. Create your new component

`ng g component components/MyCustomComponent -m myCutsomModule.ts`

The `-m` parameter tells the Angular CLI where your custom module is to allow it to update.

3. Allow component to be used as a WebComponent

This step is required to allow the component to be utilised in a dashboard widget. If you are just creating a standard component you can skip this step.

Open the myCustomModule.ts file in an editor. After the `@NgModule` line there needs to be an array named `entryComponents` alongside the `declarations` and `exports` arrays. If needed add the line `entryComponents[],` here.

Add our new `MyCustomComponent` to this array. 

### Create the Lit app with vite
1. Create the application via terminal where you would like it to be locally stored.\
`npm create vite@latest`
1. Name your project ie: `my-component` and select `lit` and `typescript` from the dropdown options.
1. Open the project in VS Code with `code .` (Make sure you first cd into the new project directory with `cd my-component`)sample code

### Strip the sample code to prep your project
1. Delete `my-element.ts` since we will be creating our own
1. Create `my-component.ts` in the same location as the starter code was
1. Add the following boilerplate code to `my-component.ts`
```
import { html, LitElement } from "lit";
import { customElement } from "lit/decorators.js"

@customElement('em-panel')
export class EmPanel extends LitElement {
    render() {
        return html`
        <div></div>`
    }
}
```

### Use your new component in `index.html`
1. import the script in the `<head>` tag\
`<script type="module" src="/src/my-component.ts"></script>`
1. Use the new `<my-component>` in the `<body>` tag ie:
```
<body>
  <my-component></my-component>
</body>
```

### Upload this starter code to github so your next component can begin from this point
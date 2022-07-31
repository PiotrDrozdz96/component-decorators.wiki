### `@Component({ options })`

#### Options

| Name     | Type              | Description                                                                                     |
| -------  | ----------------- | ----------------------------------------------------------------------------------------------- |
| selector | string            | Name of the tag to use. Must include a '-' (minus)                                              |
| template | string (optional) | An inline template for an web component                                                         |
| extends  | string (optional) | The extends property, specifies the built-in element your element inherits from, if any (only relevant to customized built-in elements)|
| style    | CSSStyleDeclarations (optional) | The style property specifies an inline style for an element.                      |
| providers | Component[] (optional) | Array of components/providers, which become parents of template                           |
| slots     | boolean (optional)     | Enable slots in custom component                                                          |

Replacement for customElements.define(tagname, element, options). To be put right above the class declaration of the web component. In template you can interpolate paramaters of component lik this `<template slot="{{states.TABLE}}">`. WARNING! It's only initial value. If value will be change, in DOM stay initial value. If you want rerender value use @State decorator or change value in other way. Additionally if component use slots and filled it with own parameters you can use scopeProps to keep interpolate inside template.
````html
  <template slot="trow">
    <tr id="{{ scopeProps('id') }}">
      <td>{{ scopeProps('name') }}</td>
    </tr>
  </template>
````
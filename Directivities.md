```` import 'component-decorators/directivities````

### `<web-for>`

Parameters

| Name          | Type    | Description                                      |
| ------------- | ------  | ---------------------                            |
| collection    | Observable<Array> | Iterated array                         |
| initChild     | ($child: HTMLElement) | function will be fire when new child was added to DOM | 


### `<web-if>`

Attributes

| Name          | Type    | Description                                      |
| ------------- | ------  | ---------------------                            |
| condition     | boolean | Condition determines whether to render content   |


### `<web-router>`

Attributes

| Name          | Type                 | Description                                      |
| ------------- | ------               | ---------------------                            |
| level         | number (default: 0)  | Determines which url directory will be checked   |


`<web-router>` is component changing content based on window.location.pathname. To use web-router you must initialize it like this.
  
````ts
  const routes: WebRoutes = {
  '/1': () => '<div>1</div>',
  '/2': () => '<div>2</div>',
  '/todo-list': () => '<app-todo-list></app-todo-list>',
  default: () => '<div>default</div>',
};

@Component({ selector: 'app-root', template })
export default class RootComponent extends HTMLElement {
  @Ref('web-router') $routerElement: WebRouterDirective;

  connectedCallback() {
    whenDefined('web-router', () => {
      this.$routerElement.init(routes);
    });
  }
}
````

### `<web-switch>`

Attributes

| Name          | Type    | Description                             |
| ------------- | ------  | ---------------------                   |
| state         | string  | Determines which slot will be rendered  |

Methods

| Name          | Description                                           |
| ------------- | ---------------------                                 |
| onStateChange: (state: string) => void | Fired when state will change |

Slots

| Name          | Description                               |
| ------------- | ---------------------                     |
| String        | Rendered when state is equal as slot name |

### `<web-link>`
  
`<web-link>` is special link component which cooperate with `<web-router>`
  
Attributes

| Name          | Type   | Description           |
| ------------- | ------ | --------------------- |
| type          | 'back' \| 'forward' \| 'go' \| 'push' \| 'replace' | Name of method from window.history |
| delta         | number | argument to back method |
| data          | json   | state to push and replace method |
| href          | string | href to push and replace method |
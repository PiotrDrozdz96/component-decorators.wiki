`import [helperName] from 'component-decorators/helpers/[helperName]`
  
### `createElement(quelifiedName, params, children)`
  
Parameters
  
| Name          | Type   | Description           |
| ------------- | ------ | --------------------- |
| quelifiedName | string | Name of tag. It used in `document.createElement(qualifiedName)`  |
| params        | ElementParams \| null | Params for created element |
| children      | Element[] (optional) | Children for created element |

### `createCustomElement(quelifiedName, params, children)`

Parameters
  
| Name          | Type   | Description           |
| ------------- | ------ | --------------------- |
| quelifiedName | string | Name of custom tag.   |
| attributes    | object | Atrtibutes of custom element |
| props         | object | Other props of custom element |

### `createHtmlTemplate(template: string)`

This function create function template with the same rules i described higher describing @Component decorator.

Examples

````ts
  this.tableRowTemplate = createHtmlTemplate(this.$slots.trow);

  this.innerHtml = template(this);
````

### `htmlMap(collection, iteratte)`

Parameters

| Name          | Type   | Description           |
| ------------- | ------ | --------------------- |
| collection    | array of objects | collection to iterrate  |
| iteratte      | function(item) | callback function to map |

The basic usage is use this function to loop rendering with using template from `createHtmlTemplate`.

````ts
  this.tbody = htmlMap(collection, this.tableRowTemplate);
````

### `new Observable<T>(data: T)`
  
This class create Observable value
  
Methods
  
`subscribe((data: T, oldData: T) => void, runInit) => unsubscribe`
  
`next(data: T) => void;`

`get() => T`
  
Examples
  
Declaration
````ts
  public loading = new Observable<boolean>(false);
````
  
Observe
  
````ts
  private loadingUnsubscribe: () => void;
  
  connectedCallback() {
    this.loadingUnsubscribe = this.loaderProvider.loading.subscribe((loading) => {
      this.style.display = loading ? 'flex' : 'none';
    }, true);
  }

  disconnectedCallback() {
    this.loadingUnsubscribe();
  }
````
  
Change value
  
````ts
  connectedCallback() {
    this.loaderProvider.loading.next(true);
    setTimeout(() => {
      this.loaderProvider.loading.next(false);
    }, 1000);
  }
````

### `webHistory`
It is special version of window.history contain exactly the same properties, but cooperate with `<web-router>`
  
### `whenDefine(selector, callback)`
It is syntactic sugar for `window.customElements.whenDefined(selector).then(callback)`
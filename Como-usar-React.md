
```js
npm i @wizsolucoes/wiz-powerbi
```

## React.js

### Passo 1 - React.Dom
Geralmente você encontra o React.Dom no seguinte caminho `src/index.js` ou `src/index.ts`, esse é o inicializador do React, iremos implementar nosso componente nele. 
***
importe
```js

import { applyPolyfills, defineCustomElements as wizPowerbiDefine } from '@wizsolucoes/wiz-powerbi/loader';;

```
no final do arquivo src/index.js você chama o que importou da seguinte maneira.

```js
applyPolyfills().then(() => {
  wizPowerbiDefine();
});
```
### Tag html
```jsx
<wiz-powerbi
 id-pbi={state.id}
 embed-url={state.embedUrl}
 token={state.token}
>
</wiz-powerbi>
```

Você também pode olhar na documentação do Stenciljs 
[Stencil documentação React](https://stenciljs.com/docs/react)

```js
npm i @wizsolucoes/wiz-powerbi
```

## Angular.js

### Passo 1 - app.module.ts
Deve ser adicionado no arquivo _**app.module**_ a inclusão de CUSTOM_ELEMENTS_SCHEMA
***
importe
```js
import { CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';

```
Adicione no final do @NgModule
```
@NgModule({
  ...
  schemas: [CUSTOM_ELEMENTS_SCHEMA]
})
```
É _**CUSTOM_ELEMENTS_SCHEMA **_necessário incluir em qualquer módulo que use elementos personalizados.

### Passo 2 - main.ts

```js
import { defineCustomElements as wizPowerbiDefine } from '@wizsolucoes/wiz-powerbi/loader';
```
no final do arquivo main.ts você chama o que importou
```
wizPowerbiDefine()
```

Você também pode olhar na documentação do Stenciljs 
[Stencil documentação Angular](https://stenciljs.com/docs/angular)
# Important

Issues of this repository are tracked on https://github.com/aspnetboilerplate/aspnetboilerplate. Please create your issues on https://github.com/aspnetboilerplate/aspnetboilerplate/issues.

# abp-ng2-module

## Installation

Install the Angular 22-compatible version from this fork:

```bash
npm install github:NotaBot-Cloud/abp-ng2-module#master
```

When npm installs the GitHub dependency, it builds the Angular library and packages the compiled output automatically.
## Development

To generate all `*.js`, `*.js.map` and `*.d.ts` files:

```bash
$ ng build abp-ng2-module --configuration=production
```

## AbpHttpInterceptor

In order to use AbpHttpInterceptor in your module, first import it and AbpHttpInterceptor into your module like below;

```ts
import { AbpModule } from '@abp/abp.module';
import { AbpHttpInterceptor } from '@abp/abpHttpInterceptor';
import { HTTP_INTERCEPTORS } from '@angular/common/http';
```

then, add it to your module providers like below;

```ts
imports: [
    ///other imports
],
providers: [
    ///other providers
    { provide: HTTP_INTERCEPTORS, useClass: AbpHttpInterceptor, multi: true }
]
```

## License

MIT
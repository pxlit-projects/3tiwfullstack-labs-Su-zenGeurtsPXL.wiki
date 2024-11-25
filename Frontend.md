# Chapter 1: Introduction
- Inleiding web applicaties
- Wat is Angular
- Wat is Typescript
- Opzetten development omgeving
    - NodeJS `v20.16.0`
    - NPM `v10.7.0`
    - Angular `v18.2.4`
    - IDE → Visual Studio Code (Microsoft) OF Webstorm (IntelliJ)
    - Debugging
- Webpack = bundler → Vite is beter (Angular gebruikt onderliggend Vite)
- Demo: First Angular app
    - `ng help`
    - `ng new <projectnaam>`
        - Style: CSS
        - Server side rendering: No
    - `ng serve -o`

# Chapter 2: Typescript
- Introductie TypeScript
- TypeScript Syntax
- Definitie van variabelen
- Definitie van arrays
- Classes en Objecten
- Interfaces
- Functies & methodes
- Werken met modules
- Var, let & const
- Arrow functies
- Template strings
- Strict mode

# Chapter 3: Components
- Wat is een component
- Opbouw van een component
- Annotatie component
- Components maken
- Lyfecycle hooks
    - `ngOnInit()`
    - `ngOnChanges()`
    - `ngOnDestroy()`
    - `ngAfterViewInit()`
- Demo: Login-component
- `ngModel()`
- Interpolation
- Event handling

# Chapter 4: Binding & directives
- Databinding
    - Description
- One-way binding
    - Interpolatie `{{ variable_name }}` → Pipe possible in interpolation
    - Referrentievariabelen `#varname`
- Two-way binding
    - Input `[(ngModel)]="variable_name"`
    - Functies `(click)=‘fname()’`
    - Properties in tag `[disabled]=“isDisabled”`
- Demo: Data-binding
    - One-way
        - Data
        - Output
    - Two-way
        - Input
        - Event
- Event-handling + Demo
- Nested components + Demo
    - Parent to child
    - Child to parent
- Attribute directives - property bindings
    - Component → selector tag `<app-login></app-login>`
    - Attribute directives → element `ngStyle` `ngClass`
    - Structural directives → DOM `ngIf` `ngFor` `ngSwitch`

# Chapter 5: Forms
- Types of forms in Angular
    - Databinding and forms
    - Template driven forms
    - Reactive forms
- Template driven forms
    - Form
    - Validation
        - minLength
        - maxLength
        - required
        - pattern
    - Show messages with(out) errors
    - Input types
- Demo: Template driven forms
- Reactive forms
    - `FormGroup`, `Validators`, `FormControl`
- Demo: Reactive forms

[dia 27]

# Chapter 6: Services & DI
- Service in Angular
    - `@Injectable`
    - Provider → interface
- Dependency Injection
    - Providers
        - Global level
            - Within service
            - Shared in the application
            - `providedIn: 'root'`
        - App.config level
            - App.config.ts
            - Shared across all components
            - `providers: [{ provide: HeroService }]`
        - Component level
            - X.component.ts
            - One instance for that component
            - `providers: [PetService]`
    - `@Inject()`
    - Service global or local
- Access
    - Only injectable if services is known
    - Injectors → hierarchy
- [EXTRA: Documentation about Dependency Injection](https://angular.dev/guide/di/dependency-injection#providing-a-dependency)

# Chapter 7: HTTP
- HTTP Client
    - What?
    - How?
    - RxJS
        - Datastreams
        - Observable
        - Operators → pipe
        - `tap` operator
        - `map` operator
        - `catchErrors` operator
- Data with local JSON file
    - Class for objects
    - Local JSON file with objects (data)
    - Service with HTTP requests
        - `HttpClientModule` → `app.module.ts`
        - `HttpClientModule` → DI
        - Link to JSON file
        - GET method → returns Observable with array of object
    - Implementation in component
        - Service → DI
        - Subscription to Observable → `ngOnInit()`
- Data with external API
    - Service with HTTP requests
        - `HttpClient` → DI
        - `provideHttpClient` → `app.config.ts`
        - GET request → automatic parsed from JSON to javascript objects/arrays
        - Implementation in component
            - Service → DI
            - Subscription to Observable → `ngOnInit()`
    - Unsubscribe → `ngOnDestroy()`
    - Mapping possible with personal map method
    - GET with headers
    - POST, DELETE, PUT, PATCH
    - Functions
        - Async Pipe → automatic subscription to Observable
        - Pipe `|`→ manipulate data → personal pipes possible
        - Filter
            - Big data sets → in Backend
            - Small data sets or restricted data → in Frontend (DONT use pipes but methods from service/component)
            - RxJS, Signals
- [EXTRA: Dia with links to interesting APIs](https://docs.google.com/presentation/d/1mCFesigLlvEYW_R-fF7exUq9UgqiwLw3XKhUznPrepY/edit#slide=id.p46)

# Chapter 8: Routing
- Navigation
    - Click → Link
    - Code → Component, serviceprovider, …
- Router
    - Base `<base href="...">`
    - Variable in `app.routes.ts`
- Router order
    - Chronically
    - `redirectTo` property
    - 404 page LAST
- `provideRouter(routes)` in app.config.ts
- In view →  `[routerlink]`
- In component
    - Import `Router`
    - Dependency injection
    - Call in method
- Router outlet
    - Render components
    - `app.component.html`
- Passing data with router
    - Navigating with parameter
        - View: `[routerLink]`
        - Controller: `router.navigate()`
    - Catching
        - Component: `activatedRoute`
            - Synchroon
            - Asynchroon
    - Multiple
- Routeguards
    - `canActivate`
    - `canDeactivate`

# Chapter 9: Deployment
- Development workflow
- Environments
- Configuration
- ng deploy
- npm run build
- ng build
- Manual deploys
- Web server configuration
- Docker file
    - Basics
    - Multistage builds
- Docker compose
- Build once, deploy anywhere
- CORS

### Run and build Docker
```bash
ng build --configuration=production
docker build -t customer-app .
docker run -d -p 8080:80 customer-app
```

### Rebuild Docker
```bash
docker run -d -p 8080:80 --rm --name <container-id> customer-app
```

# Chapter 10: Unit testing
```bash
ng test --no-watch --code-coverage
```

# Chapter 11: Angular Material
- [Angular Material](https://material.angular.io/)

```bash
ng add @angular/material
```

```bash
ng add @angular/cdk
```
- Voorbeelden
    - Slider
    - Form field
    - Form error messages
    - Sidenav
    - Datatables
        - Pagination
        - Sorting
        - Filters
    - Dialogs & modals
    - Snackbar

- [Jest](https://jestjs.io/docs/getting-started)
- [Jest in de slides](https://timdeschryver.dev/blog/integrate-jest-into-an-angular-application-and-library#adding-jest)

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
    - `ngOnInit`
    - `ngOnChanges`
    - `ngOnDestroy`
    - `ngAfterViewInit`
- Demo: Login-component
- `ngModel`
- Interpolation
- Event handling

# Chapter 4: Databinding, eventbinding & directives
- Databinding
- One-way binding
    - Interpolatie `{{ variable_name }}`
    - Referrentievariabelen `#varname`
- Two-way binding
    - Input `[(ngModel)]="variable_name"`
    - Functies `(click)=‘fname()’`
    - Properties in tag `[disabled]=“isDisabled”`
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

# Chapter 4: Databinding, events & directives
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
Welcome to the 2017-12-angular-workshop-neuss wiki!

## Toggle Boostrap Nav

```html
<nav [class.opened]="navIsOpen">...</nav>
```

```ts
  ngOnInit() {
    this.router.events
      .filter(event => event instanceof NavigationEnd)
      .subscribe(() => {
        this.navIsOpen = false;
      });
  }
  toggle() {
    this.navIsOpen = !this.navIsOpen;
  }
```
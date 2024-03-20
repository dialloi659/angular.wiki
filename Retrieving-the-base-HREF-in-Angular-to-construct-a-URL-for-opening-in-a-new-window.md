```typescript
import { Component, Inject } from '@angular/core';
import { APP_BASE_HREF } from '@angular/common';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(@Inject(APP_BASE_HREF) public baseHref: string) {  }
  public openNewWindow= (id: string) => {
    const route = `users/details/${id}`;
    const baseUrl = window.location.origin;
    const baseHref = this.baseHref || '/';
    const url = `${baseUrl}${baseHref.endsWith('/') ? baseHref : baseHref + '/'}${route}`;
    window.open(url, '_blank');
  }
}
```

### Provider config
```typescript
@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  providers: [
    {
      provide: APP_BASE_HREF,
      useFactory: (s: PlatformLocation) => s.getBaseHrefFromDOM(),
      deps: [PlatformLocation]
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}

```
# My Movies App

## User guide:

**The app can run on a emulator but it is easier to run off of a web browser**

**(Requirements):**
* Ionic
* Node
* Angular
* Npm
* (optional): ios or android emulator for plugins

### **Commands Required to run app**
> ionic s


***

### **(optional) Commands Required to run app using emulator**

> npm run build

> npx cap sync

> ionic capacitor build

> ionic s

## Launch Page
* The launch page has buttons which redirect you to relevant pages
* Also has a card which gives a brief of the apps functions

![image](https://github.com/cian74/Mobile60Project/assets/131063119/d03fdb7e-b65c-4e73-a27d-829275b88b9e)

## Movie home page
* The movie list page contains a list of movies which use an InfiniteScrollEvent to load more movies

* The search bar also lets the user search directly from the tmdb database

![image](https://github.com/cian74/Mobile60Project/assets/131063119/b69007da-3c68-484f-8037-becc5fe19d85)

* The results are filtered and display the 3 options most similar to the search term.

![image](https://github.com/cian74/Mobile60Project/assets/131063119/23f938b8-bf75-46b0-859a-5830a749176d)

## Details page

* When the user clicks on a movie it redirects them to a details page which displays various details gathered from the api.

![image](https://github.com/cian74/Mobile60Project/assets/131063119/a369e789-5e3f-41bb-a30b-c0fb5fdcd2a7)

* The user has the option to add the movie to the watchlist. If the movie is already in the watchlist it wont be added.

![image](https://github.com/cian74/Mobile60Project/assets/131063119/9ed7aacf-9685-4609-b244-b26fbf40ab92)

## Watchlist Page

* The watchlist page displays all movies added to the watchlist by the user. 
* The watchlist will be saved to storage before termination of the app.
* The can rate the movie or remove it.
* The rating is also saved to storage upon termination.

![image](https://github.com/cian74/Mobile60Project/assets/131063119/d4c51592-5d11-4bc4-9578-60ca20d7f0a9)


## References

> https://forum.ionicframework.com/t/best-practice-for-importing-mobile-only-capacitor-plugins/210090

> https://ionic.io/blog/building-angular-apps-with-ionic-and-standalone-components

> https://ionicframework.com/docs/api/searchbar#debounce

## Project requirements:

* Data Binding properties: 

> Interpolation: {{ item.title }} {{ item.release_date | date:'y' }} {{ item.vote_average }}

> Property Binding: [routerLink]="['/details', item.id]" in <ion-item>. [src]="imageBaseUrl + '/w92' + item.poster_path" in <img> 

> Event Binding: (ionInfinite)="loadMore($event)" in <ion-infinite-scroll>.

> Attribute Binding: [message]="error" in <ion-alert>. [loadingSpinner]="crescent" in <ion-infinite-scroll-content>

* Minimum four pages: 

> Launch

> Home

> Details

> Watchlist

* Ionic Capacitor plugin:

> Keyboard

* Data Persistence

>  `await this.storage.create();` `const savedWatchlist = await this.storage.get('watchlist');`



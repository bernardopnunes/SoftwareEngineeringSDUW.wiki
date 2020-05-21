# Compare of Angular and Vue.js

![vs](https://upload-images.jianshu.io/upload_images/13908708-62083cfa9a4f8469.png?imageMogr2/auto-orient/strip|imageView2/2/format/webp)

## Group: Beauty and the Beast

![team](https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1590044374366&di=2644630646350ae0fbbba48822211c8b&imgtype=0&src=http%3A%2F%2F5b0988e595225.cdn.sohucs.com%2Fimages%2F20171203%2F4c172a1580a348f6ad0f9bf254ad0659.jpeg)
## Guide
* <a href="#angular"> Angular </a>
* <a href="#vue"> Vue.js </a>
* <a href="#vs"> Comparison </a>
* <a href="#code"> Analysis of Usage and Code </a>
* <a href="#sum"> Summary </a>
* <a href="#reference"> References </a>

<a id="angular" />

## Angular

Angular is a part of the JavaScript ecosystem and one of the most popular software development instruments today. It was introduced by Google in 2009 and received warm commendation from the development community. According to the 2019 StackOverflow survey, 30.7 percent of software engineers now apply AngularJS and the new version Angular 2+ to create user interfaces. Since the beginning of 2019, the Angular developer community has grown 50 percent compared to 2018, as stated in NG-Conf 2019.

### MEAN Stack

Angular belongs to the so-called MEAN stack. The acronym describes four technologies that cover major software product development aspects.

M – MongoDB, NoSQL (non-relational) database

E – Express, back-end middleware

A – Angular, front-end framework

N – Node.js, runtime environment. (Learn more about Node.js pros and cons in our dedicated article.)

While engineers may be using Angular regardless of other technologies in the stack, they can always rely on an existing firm ecosystem that also has its full-stack developers, specialists covering all aspects of software development.

### Pros of Angular
*  Component-based architecture that provides a higher quality of code
*  RxJS: efficient, asynchronous programming
*  High Performance
*  Google Long-Term Support
*  Powerful ecosystem
*  Angular directives
### Cons of Angular
* Divided and churning community
* Migrating legacy systems from AngularJS to Angular requires time
* Angular is verbose and complex
* Steep learning curve

### Angular is for enterprise-scale applications
Claiming that new Angular is controversial would be too euphemistic. If you were to read different feedback posts from the development community, it’s likely that you’d stumble over complaints rather than excitement. But we aren’t that pessimistic about Angular.

The use of TypeScript for increasing the maintainability of code, the performance score that improves as you make more complex applications, and specific ecosystem choices hint that Angular is likely to become the main instrument for long-term and heavy-investment projects where a steep learning curve is compensated for by stability and ongoing tech support.


<a id="vue" />

## Vue.js

VueJS is an open source progressive JavaScript framework used to develop interactive web interfaces. It is one of the famous frameworks used to simplify web development. VueJS focuses on the view layer. It can be easily integrated into big projects for front-end development without any issues.

The installation for VueJS is very easy to start with. Any developer can easily understand and build interactive web interfaces in a matter of time. VueJS is created by Evan You, an ex-employee from Google. The first version of VueJS was released in Feb 2014. It recently has clocked to 64,828 stars on GitHub, making it very popular.

### Pros of Angular

1. Vue is called a progressive framework.

This means that it adapts to the needs of the developer. While other frameworks require a complete buy-in from a developer or team and often want you to rewrite an existing application because they require some specific set of conventions, Vue happily lands inside your app with a simple script tag, to start with, and it can grow along with your needs, spreading from 3 lines to managing your entire view layer.

2. It's an elegant combination of structure and simplicity.

The data for the view goes in an object called data, but the data can get there and look however you want. Any functions you'll write as callbacks for events go into a methods object, but they can do or return whatever you want. Vue.js just knows when things change and updates your views. And you write less code.

3. Single File Components

A concept of Single File Component is a fresh approach to separation of concerns. Vue files support HTML syntax, CSS preprocessors of choice and even allows you to encapsulate styles to a scope of a component.

4. Class Binding

HTML class binding allows you to pass an object to v-bind:class to dynamically toggle classes. It can coexist with regular class attribute and after evaluation both values will be merged together. And the bound object doesn't have to be inline!

5. Style Binding

And the same thing goes for inline style binding. It's almost like writing pure CSS, and you can use both pascal and kebab case.

6. Fast rendering ensured by virtual DOM and minimal load time

Vue.js is only ~30 KB gzipped with the core module, the router and Vuex.

A minimal footprint offers short load time, meaning higher speed for users and better ranking on the speed criterium for Google crawler.

7. Core team supported libraries

Although Vue's ecosystem is by no means as vast as React's, the key libraries are maintained by Vue core-team members and get updates along with parent library.

![library](https://selleo.com/uploads/vue.png)

### WHY IS VUE.JS SPECIAL?

The greatest benefit of Vue in the war of vue vs angular is it’s absence of pedigree. It is fresh and has little baggage. It has been learning from the mistakes and successes of React & Angular. The way we see it, Vue is lightweight & easy to learn.

### MVVM

![mvvm](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/enterprise-application-patterns/mvvm-images/mvvm.png)

*  MVVM = model, controller, cache, view = two-way communication = rich interactivity

The difference here is the presence of View Model. It is kind of an implementation of Observer Design Pattern, where changes in the model are represented in the view as well, by the VM. Eg: If a slider is changed, not only the model is updated but the data which may be a text, that is displayed in the view is updated as well. So there is a two-way data binding.

<a id="vs" />

## Comparison

<a id="code" />

## Analysis of Usage and Code

<a id="sum" />

## Summary

<a id="reference" />

## References

1. https://www.altexsoft.com/blog/engineering/the-good-and-the-bad-of-angular-development/
2. https://selleo.com/blog/vuejs-the-progressive-javascript-framework
3. https://prismic.io/blog/3-reasons-to-use-vuejs-in-your-next-web-project
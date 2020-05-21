## Groups: 
1. California
2. EDG

* [what is SpringMVC](#1)
* [why we use SpringMVC](#2)
* [Strength of SpringMVC](#3)
* [SpringMVC Advantages](#4)

# <h2 id='1'>what is SpringMVC</h2>
Spring MVC is based on the huge ecology of spring technology. With the help of MVC programming concept, it implements java servlet technical specifications.

# <h2 id="2">why we use SpringMVC</h2>
The problem with many applications is that there is a tight coupling between the objects that handle the business data and the views that display the business data. Generally, the command to update business objects is initiated from the view itself, which makes the view highly sensitive to any business object changes. Furthermore, there is no flexibility when multiple views depend on the same business object.
Spring web MVC is a lightweight web framework based on Java that implements the request driven type of Web MVC design pattern, that is, using the idea of MVC architecture pattern to decouple the responsibilities of the web layer. Request driven means using the request response model. The purpose of the framework is to help us simplify development. Spring web MVC is also to simplify our daily web development.

# <h2 id="3">Strength of SpringMVC</h2>
1. Spring MVC implements the core concept of ready to use MVC. It provides a large number of functions related to this mode for controllers and handlers. When adding inversion of control (IOC) to MVC, it decouples the application program and provides the flexibility of changing components dynamically through simple configuration changes. Spring MVC gives you complete control over all aspects of your application.
2. Spring's Web MVC module is designed around the dispatcher servlet. Dispatcherservlet dispatches requests to handlers, performs view parsing, handles locale and topic parsing, and provides support for uploading files. 
3. The dispatcher servlet uses handler mapping to determine which handler should handle incoming requests. Handler mapping is only used to identify which handler is used to process the mapping of a specific URL pattern. The handler is an implementation of the controller interface with only one method, modelandview handlerequest (request, response). Spring also has some advanced handler implementations available; one of the important advanced handler implementations is simpleformcontroller, which provides functions such as binding command objects to forms and performing validation on them.

# <h2 id="4">SpringMVC Advantages</h2>
1. Clear role division: dispatcher servlet, request to processor mapping, handler adapter, viewresolver, controller, validator, command object The object to which the request parameter is bound is called the command object, and the form object (the object provided by the form object for the form display and submission is called the form object).
2. The division of labor is clear, and the expansion point is quite flexible, which can be easily expanded, although it is almost unnecessary;
3. Because the command object is a POJO, it can be used as a business object directly without inheriting the framework specific API;
4. Seamless integration with other spring frameworks is not available in other web frameworks;
5. It can be adapted to support any class as a processor through handleradapter;
6. Customizability, handlermapping, viewresolver, etc. can be very simple customization;
7. Powerful data validation, format and binding mechanism;
8. The mock object provided by spring can be used for simple unit test of web layer;
9. The support of localization and theme resolution makes it easier for us to switch between internationalization and theme.
10. Powerful JSP tag library makes JSP writing easier.<br>
……………… For example, restful style support, simple file upload, contractual programming support with convention greater than configuration, zero configuration support based on annotation, etc.
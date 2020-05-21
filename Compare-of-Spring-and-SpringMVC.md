# Group
EDG

# Index
1. Spring
* [introduction](#1)
* [advantages and disadvantages](#2)
2. SpringMVC
* [introduction](#3)
* [advantages and disadvantages](#4)
3. [Comparison](#5)
4. [Summary](#6)
5. [References](#7)
6. [Division of labor](#8)

# Spring
1. <h2 id="1">introduction</h2>
2. <h2 id="2">advantages and disadvantages</h2>

# SpringMVC
1. <h2 id="3">introduction</h2>
2. <h2 id="4">advantages and disadvantages</h2> 

<h1 id="5">Comparison</h1>

The creation of Spring container in contextloaderlistener is mainly used for some components that the whole web application needs to share, such as Dao, connectionfactory of database, etc.; while the container of SpringMVC created by dispatcher servlet is mainly used for some components related to the servlet, such as controller, viewresolver, etc. The relationship between them is as follows:

***

1. Range
The child container (SpringMVC container) can access the bean of the parent container (Spring container), and the parent container (Spring container) cannot access the bean of the child container (SpringMVC container). That is to say, when getBean is in SpringMVC container, if the corresponding bean cannot be found in its own container, it will go to the parent container, which also explains why the controller created by SpringMVC container can get the service component created by Spring container.

***

2. Specific implementation
In the specific implementation of Spring, both the child container and the parent container are put into the ServletContext through the setAttribute method of ServletContext. However, contextloaderlistener will create ApplicationContext before dispatcher servlet. When dispatcher servlet creates ApplicationContext, it will first find ApplicationContext created by contextloaderlistener, and then pass the latter ApplicationContext as a parameter to the setparent() method of ApplicationContext of dispatcher servlet. In other words, the creation of a child container depends on the creation of the parent container, which is created before the child container. In spring source code, you can FrameServlet.Java Find the following code in:
>     wac.setParent(parent);
  Among them, WAC is the ApplicationContext created by disptcherservlet, while parent is the ApplicationContext created 
  by contextloaderlistener. After that, the framework will call setAttribute () method of ServletContext to add WAC to 
  ServletContext.

***

3. Configuration of Spring container and SpringMVC container
* Configuration of Spring container
The Spring root container is responsible for the registration of all other non controller beans:
>     <context:component-scan base-package="cn.edu.tju.rico">
>     <context:exclude-filter type="annotation" expression="org.springframework.stereotype.Controller" />
>     </context:component-scan>

* Configuration of SpringMVC container
SpringMVC is only responsible for the registration of controller related beans, where @controlleradvise is used to enhance the controller, and is often used to implement global exception handling classes:
>     <context:component-scan base-package="cn.edu.tju.rico" use-default-filters="false">
>     <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller" />
>     <context:include-filter type="annotation" expression="org.springframework.web.bind.annotation.ControllerAdvice"/>
>     </context:component-scan>

***
In general, Spring is the container framework of IOC and AOP. SpringMVC is a web framework added based on Spring functions. If you want to use SpringMVC, you must first rely on Spring.
In a simple way, you can compare SpringMVC to struts.
Spring is the container framework of IOC and AOP. SpringMVC is a web framework added based on Spring functions. If you want to use SpringMVC, you must first rely on Spring.

<h1 id="6">Summary</h1>

Spring is like an engine,and Spring MVC is an MVC framework based on Spring.Spring's two core AOP and IOC can be used independently for any application, including integration with MVC frameworks such as struts and ORM frameworks such as hibernate. At present, many companies use spring + struts (2) + Hibernate as their so-called lightweight development. Spring MVC is an MVC framework. Spring MVC annotation type development is more convenient than struts 2, and can directly replace the above struts (of course, as a very mature MVC, the function of struts is better than spring, but spring MVC is enough). Of course, the execution efficiency of spring MVC is higher than that of struts, because the value stack of struts affects the efficiency.

<h1 id="7">References</h1>
<a href="https://www.cnblogs.com/rainbow70626/p/9784938.html">https://www.cnblogs.com/rainbow70626/p/9784938.html</a>
<a href="https://blog.csdn.net/qq_35251019/article/details/74963347">https://blog.csdn.net/qq_35251019/article/details/74963347</a>
<a href="https://www.cnblogs.com/hafiz/p/5875740.html">https://www.cnblogs.com/hafiz/p/5875740.html</a>

<h1 id="8">Division of labor</h1>

* Chen Wang(@zhaoboy02)->Spring
* Mengdian Xie->SpringMVC
* Yimin Zhang(@xiaozhuzhu2333)->Comparison
* Junyi Li(@lijunyi3399)->Summary
* Yizhao Yang and Mengjie Liu(@liumengjie0119)->Poster
* Zhao Xu and Rui Zhang->Presentation

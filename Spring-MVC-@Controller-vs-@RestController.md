http://javasampleapproach.com/spring-framework/spring-mvc-rest-difference-between-controller-and-restcontroller


The Spring Web MVC uses a DispatcherServlet which handles all HTTP Requests and Responses.
This is lean workflow of Spring MVC Web:
– DispatcherServlet uses HandlerMapping to know and call appropriate Controller.
– Appropriate Controller calls the right service methods and these methods will set model data based on defined business logic and returns View name to DispatcherServlet.
– DispatcherServlet uses ViewResolver to choose appropriate View for the request.
– When View is finalized, DispatcherServlet passes the model data to the View.

With new approach, we can return data directly from Controller without finding appropriate View by using annotation @ResponseBody over method.
Hence:
– @Controller is used to mark classes as Spring MVC Controller.
– @RestController is the same as @Controller, but added @ResponseBody annotation.
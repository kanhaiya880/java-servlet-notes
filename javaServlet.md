# Java EE / J2EE (Now Jakarta EE):

- is a set of specififications that extends java SE to provide tools for enterprice application including we applications, restful API's etc.
- Some key component of java EE are SERVERLET, 
1. JSP (java server pages), 
2. JSF (java server faces),
3. EJB( enterprice java beans), 
4. JPA (java persistence API)

## Web application

- any application which runs on on web is know as web application
- it has component like jsp,SERVERLET etc and other elements such as HTML,CSS,Java SERVERLET
- this components execute in web server and generate http request

## website
- it is collection of webpages that may content some content like images , videos.
- There are Two types of website
1. STATIC website that provide some sort of information that can not be change.
2 DYNAMIC website dynamically changes information of pages using different techanologies.

- Http stands for hypertext transfer prototocol
that's why we say http is stateless prototocol


## Webserver
- a Webserver is a software that handles http request and responses.
- it serves static content like html,css,js etc.
- Examples : apache http server , ngix

- a pure web server can not run java servlets of jsp's for that we need web container

## Web Container ( servlet container)
- a web-container is part of application server or specialized server like apace tomcat. 
it manages life cycle of servlet and jsp's,enabling execution of DYNAMIC we content.

- Example : apache tomcate , jt, glass fish , etc.


- responsiblities of web container
1. request handling
2. response handling
3. security and session management

## Servlet
- servlet are java program that's run on server and handle client request to generate dynamic web content.
they are key component of java EE for developing web application's

- Request : it represent's the client request to the server. it contains  ( get,post,put,patch ), header, parameter's , request , body.
- Response : it represent's the server response the server response to the client. it includes the status code,
headers and response body ( html,json etc.)


## Servlet life Cycle

- servlet life cycle managed by the web container
- it has four stages:

1. loading and instanciation
- when the web containers starts or when request is received for the servlet container load the servelet class.
if any instance of servlet doesn't exsist , server creates single instance

2. initialization  (init method)
- this method is called only once after the server instance is created. it used to initialize the servelet, 
setting up data base connection, reading configuration files.

3. request handling ( service method )
 this method is called for each request to the servlet. it responsible for 
the processing the client request and generating responce

4. distruction ( distroy method)

this method is called only once before servelet called unloaded or distroy used to clean up 
resources like closing database connection


-  type of servelet 

1. Generic Servlet

the servelet class extends to javax.servelet.genric.GenericServletClass. it provides protocol independ way to handle request and generate responses,
it often used for the custom protocols or non http base communication and it less common in modern web development

2. HttpServlet 
 the servlet class extends to javax.servelet.http.HttpServletClass  it speicial designed to
handle http request and responces and provide methods like to doGet(),doPost(),doPut(),doDelete() etc , 
to handle http request and it is most commonly used for web applications


- Commonly usde Http Methods

1. Get() : it is used retrieve data from the server 
2 Post() : used to push to server
3. Put() : used for updata from theserver
4. Delete() : used to delete data from the server .


### enter-Servlet communication

- in webdevelopmet , enter servlet communication referse to the technic used by to share information to each other.
servlet are programed to run on webserver and handle request of web browser since a single servlet might not all the information
needed to process a request , servlet often meet to communicate with each other to fulfill the user request some common way's communicate
to each other are:

1. RequesDispatcher
	RequesDispatcher interface allows a servlet to forward a request to another
	resource ( such as another servlet ,jsp file or html file) or to include a content 
	of another resource in the responce RequesDispatcher provides two methods:
	
	1. forword (request,responce)
		it forwards the request from one servlet to another resource on the server
	2.include 
		it includes the content of the another resource in the responce
	
	- key point'say
	[i] it is created by using getRequestDispatcher method
2. ContextParameter
3. RequestAttributes 


## sendRedirect method 

- it is method of the HttpServletResponse interface that used to redirect the client's browser to different url.


## servlet filter in Java

- that act's as controll value in the communication pipline between the client and the server.

- it essentilly add's interception layer fro request and responces, allowing us to perform action before 
they reach the servlet and after the servlet finshes the processing 
- filter can intercept and manipulate both the request and responce objects, this enable them to perform various task
such as data validation, authentication, autherization,


<img src="./img/filterCommunication.png">






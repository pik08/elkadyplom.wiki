Hello world - spring MVC

Struktura projektu
Framework Spring MVC jest to szkielet aplikacyjny wzorca Model-View-Controller. Modelem jest kod w javie, który wykonuje operacje walidacyjne, różnego rodzaju algorytmy oraz komunikację z bazą danych. Kontroler jest kod napisany po stronie serwera. Odpowiada za mapowanie żądań klienta do odpowiednich funkcji z modelu oraz, w niektórych przypadkach, za walidacje danych. Widok jest to plik jsp, który ma zostać przetworzony do dokumentu HTML, który z kolei będzie prezentowany użytkownikowi i za pomocą którego użytkownik będzie w stanie wykonywać komunikację z serwerem za pomocą przeglądarki. 

Ogólna struktura projektu jest pokazana na rysunku poniżej:

W związku z tym, że w Spring MVC może posiadać wiele kontrolerów, mamy wyróżniony Front controller, który przyjmuje wszystkie żądania i decyduje do jakiego kontrolera przekazać je dalej.

Powiedz “cześć” światu - Hello World
Przed tym jak zaczniemy pisać jakikolwiek kod, spójrzmy najpierw na strukturę plików, która jest zalecana dla Spring MVC. Jest ona pokazana na rysunku poniżej:![Żródło: http://crunchify.com/simplest-spring-mvc-hello-world-example-tutorial-spring-model-view-controller-tips/](http://cdn3.crunchify.com/wp-content/uploads/2013/02/CrunchifySpringMVCTutorial-by-Crunchify-Eclipse-Package-Structure.png)

W omawianiu struktury folderów skupimy się na tylko na najważniejszych, pomijając nieistotne na ten moment elementy. Zacznijmy od najogólniejszej warstwy aplikacji zgodnej z wzorcem MVC. Model i Controller są umieszczone w folderze java i należą wyłącznie do serwera i nie są dostępne użytkownikowi, View za to będzie generowany ze źródeł folderu webapp i będzie udostępniany użytkownikowi. W folderze webapp będą się również znajdować pliki typowe dla widoków: js, css. Wszystkie te pliki będą później dostępne z poziomu przeglądarki, ponieważ są potrzebne do wyświetlania strony. Pliki xml stanowią konfigurację aplikacji.

Zacznijmy od komponentów oraz kodu który będziemy potrzebowali, a to są Kontroler,  Widok oraz pliki konfiguracyjne. Nie, nie pominęliśmy modelu, w zwykłem Hello Worldzie model nic nie będzie robił, i z niego zrezygnujemy. 

Zacznijmy od narzędzia do budowania projektu - mavena i jego pliku konfiguracyjnego pom.xml. Maven ma następujące zależności:

      <!-- Spring framework --> 
	<dependency>
		<groupId>org.springframework</groupId>
		<artifactId>spring</artifactId>
		<version>2.5.6</version>
	</dependency>
 
        <!-- Spring MVC framework --> 
	<dependency>
		<groupId>org.springframework</groupId>
		<artifactId>spring-webmvc</artifactId>
		<version>2.5.6</version>
	</dependency>
 
	<!-- JSTL --> 
	<dependency>
		<groupId>javax.servlet</groupId>
		<artifactId>jstl</artifactId>
		<version>1.1.2</version>
	</dependency>
 
	<dependency>
		<groupId>taglibs</groupId>
		<artifactId>standard</artifactId>
		<version>1.1.2</version>
	</dependency>
 
	<!-- for compile only, your container should have this -->
	<dependency>
		<groupId>javax.servlet</groupId>
		<artifactId>servlet-api</artifactId>
		<version>2.5</version>
		<scope>provided</scope>
	</dependency>

Musimy jeszcze skonfigurować plik web.xml, któremu powiemy za pomocą <servlet-name>, że konfiguracja naszego kontrolera jest w pliku mvc-dispatcher. Plik web.xml ma następującą postać:

<web-app id="WebApp_ID" version="2.4" 
	xmlns="http://java.sun.com/xml/ns/j2ee" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee 
	http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">
 
  <display-name>Spring Web MVC Application</display-name>
 
  <servlet>
  	<servlet-name>mvc-dispatcher</servlet-name>
        <servlet-class>
                  org.springframework.web.servlet.DispatcherServlet
        </servlet-class>
        <load-on-startup>1</load-on-startup>
  </servlet>
 
  <servlet-mapping>
 	<servlet-name>mvc-dispatcher</servlet-name>
        <url-pattern>*.htm</url-pattern>
  </servlet-mapping>
 
</web-app>

Teraz musimy skonfigurować plik mvc-dispatch-servlet.xml (servlet- jest to nazwa, która jest dodawana automatycznie), zawartość danego pliku ma postać:

<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans 
	http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">
 
    <bean name="/welcome.htm" 
	class="com.mkyong.common.controller.HelloWorldController" />
 
    <bean id="viewResolver"
    	class="org.springframework.web.servlet.view.InternalResourceViewResolver" >
        <property name="prefix">
            <value>/WEB-INF/pages/</value>
        </property>
        <property name="suffix">
            <value>.jsp</value>
        </property>
    </bean>
 
</beans>
Tutaj mówimy naszej aplikacji, że mamy kontroler, do którego musi się odwoływać. Kontroler nazywa się HelloWorldController. Hest to najważniejszy element, który musimy tu skonfigurować. W property name=”sufix” definiujemy rozszerzenia plików widoków, które będzie widział użytkownik oraz miejsce gdzie one są.

Teraz dochodzimy do najważniejszego, napisania kontrolera:

@Controller
public class HelloWorldController{
 
	@Override
	protected ModelAndView handleRequestInternal(HttpServletRequest request,
		HttpServletResponse response) throws Exception {
 
		ModelAndView model = new ModelAndView("HelloWorldPage");
		model.addObject("msg", "hello world");
 
		return model;
	}
}
Jak widać, kontroler jest zwykłą klasą napisaną w javie opatrzoną adnotacją @Controller. Klasa kontrolera posiada jedną metodę, która przyjmuje domyślne żądanie, czyli “/” i zwraca model. Model tutaj jest rozumiany jako dane z których ma skorzystać użytkownik oraz nazwa widoku, który ma te dane przetworzyć. U nas jest to widok “HelloWorldPage”, który ma następującą zawartość:

<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html>
<body>
	<h1>Spring MVC Hello World Example</h1>
 
	<h2>${msg}</h2>
 
</body>
</html>

To jest wszystko. Nasza aplikacja jest już gotowa do kompilacji. Należy ją tylko skompilować prostym poleceniem mvn clean install, oraz zdeployować utworzony plik war do ulubionego serwera np. Tomcata.

Żródła:
http://crunchify.com/simplest-spring-mvc-hello-world-example-tutorial-spring-model-view-controller-tips/
http://www.mkyong.com/spring-mvc/spring-mvc-hello-world-example/
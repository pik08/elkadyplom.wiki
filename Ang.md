##Czym jest AngularJS?
AngularJS to framework języka JavaScript, wspierany i firmowany przez Google. Wspomaga on tworzenie aplikacji internetowych dzięki modeli projektowania stron SPA (Single-page application). Głównym zadaniem biblioteki jest wdrożenie wzorca Model-View-Controller do aplikacji internetowej tak, by łatwo zarządzać poszczególnymi elementami strony.
AngularJS wyróżnia posiadanie własnego kompilatora HTML, dzięki czemu można zaprogramować w nim wiele dodatkowych funkcjonalności, zwykle w nim niedostępnych. Kolejną charakterystyczną cechą AngularJS jest dwustronne łączenie widoku z logiką biznesową. Dzięki temu występuje łatwa i automatyczna synchronizacja danych po stronie widoku klienta z danymi po stronie serwera, zawartymi w kontrolerze. 

![](http://www.tutorialspoint.com/angularjs/images/angularjs_mvc.jpg)
![](http://moduscreate.com/wp-content/uploads/2014/10/Screenshot-2014-10-02-09.42.12.png)

##W jaki sposób MVC działa w angularze?
Do zarządzania danymi, modyfikowania ich oraz łączenia ich z widokiem służy kontroler. Jest to funkcja, które zawiera w sobie odwołania do innych obiektów i metod, których chcemy użyć w prezentacji naszego widoku na ekranie. Kolejnym ważnym aspektem AngularJS są dyrektywy, które powodują przypisanie wartości z widoku do modelu i w drugą stronę. Można użyć gotowych dyrektyw dostarczanych przez framework jak ng-model, ng-repeat, ng-show itd., ale też mogą zostać napisane przez programistę, uaktualniając je o wiele szczegółów. 
Główny obiektem naszego widoku jest $scope, który symbolizuje model aplikacji. Jest on pewnego rodzaju łączeniem pomiędzy kontrolerem lub dyrektywą naszej aplikacji a jej widokiem. Poprzez zapewnione specjalne API: $watch oraz $apply, $scope jest w stanie zaobserwować wszystkie zamiany w aplikacji i uaktualnić odpowiednio widok lub kontroler / dyrektywę. Wszystkie dyrektywy także posiadają obiekt $scope, dzięki czemu możemy przesyłać dane między kontrolerami a dyrektywami. Jest to jedyne połączenie między kontrolerem i dyrektywą, dlatego też $scope jest tak ważnym obiektem w programie.

##Quickstart
###Przygotowanie folderów
Aby zacząć pracę z AngularJS-em oraz Springiem przyjmijmy, że posiadamy juz gotowy projekt w Springu (gdybyśmy chcieli zacząć pracę z jakąkolwiek inną technologią + AngularJS kroki byłyby podobne).
Widok naszej aplikacji znajduje się w folderze webapp. W tym folderze znajdują się pliki podfoldery pliki odpowiadające za deklarację wyświetlanego widoku. W kolejnym folderze resources znaleźć możnaę biblliotekę AngularJJS + Bootstap, który jest specjalnym frameworkiem CSS bardzo często dołączany do Angulara, który usprawnia jego działania i sprawia, że nasz widok jest bardziej estetyczny i responsywny

###Intalacja
Aby zainstalować framework w naszym projekcie należy odwiedzić stronę http://angularjs.org lub główną stronę projektu w serwisie github https://github.com/angular/angular.js i ściągnąć z niej plik angular.min.js i następnie umieścić go w folderze js w resources/js. Podobnie należy postąpić z frameworkiem Bootstrap, który można ściągnąć ze strony http://getbootstrap.com. Pliki z rozszerzeniem js należy umieścić w folderze resources tak jak w przypadku AngularJS. Pliki css umieszczamy natomiast w folderze resources/css. 

###Program Hello World
Następnie tworzymy kolejny folder, w którym znajdować się będą kontrolery naszej aplikacji w Angularze. Może być to jakikolwiek nowy folder w naszym folderze webapp, dla przykładu utwórzmy folder resources/js/pages. W aplikacji musimy zapewnićzadeklarować kontrolery, które będą odpowiadać za opisywanie widoków. Tworzymy więc plik JavaScript, zawierający definicję kontrolera.
Następnie w pliku widoku .jsp deklarujemy użycie AngularJS oraz Bootstrapa tak, by aplikacja mogła znaleźć potrzebne biblioteczne piliki. Oprócz tego musimy stworzyć kontroler, który będzie odpowiadał za wyświetlany widok.  By wyświetlić zmienną przechowywaną w kontrolerze w pliku widoku .jsp musimy użyć pewniej dyrektywy, która pozwoli nam na połączenie się z widokiem.
Po tych wszystkich operacjach nasz widok będzie będzie wyglądać tak:

```javascript
<!DOCTYPE html>
<html lang="en">
   <head>
       <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.2.5/angular.min.js"></script>
   </head>

<body ng-app="myapp">
<div ng-controller="HelloController" >
   <h2>Hello {{helloTo.title}} !</h2>
</div>
<script src="<c:url value='/resources/js/pages/hello.js' />"></script>

</body>
</html>
```

A plik naszego kontrolera hello.js tak:

```javascript
function HelloController($scope) {
	$scope.helloTo = {}
	$scope.helloTo.title = “Hello”;
}
```

Jeśli natomiast chcielibyśmy użyć naszego kontrolera w naszej aplikacji utworzonej przy pomocy Spring MVC zasadniczo musimy postąpić dokładnie tak samo, z tym, że nasz aplikacja będzie pobierać i wysyłać dane przez wykorzystanie mechanizmu REST.  Spring MVC w Javie musi mieć zadeklarowanie mapowanie na jakiś adres URL, a na tan sam adres zadeklarowane mapowanie musi mieć ten kontroler AngularJS. Wtedy w kontrolerze w głównym wywołujemy do wykonania funkcję, która pobierze dane z tego URL, na który wcześniej przesłaliśmy je w kontrolerze Javy. Dzięki temu będziemy mogli odebrać dane z serwera w łatwy sposób. Z kolei gdy chcemy wywołać funkcję z kontrolera AngularJS z poziomu widoku musimy utworzyć jakiś obiekt, po którego np. przyciśnięciu utworzymy event, który wywoła daną funkcję z kontrolera, uaktualniając widok. 

```javascript
function HelloController($scope) {
	$scope.getHello = function () {
    var url = „/hello/”;
    $scope.lastAction = 'list';

    var config = {params: {page: 	$scope.assignedPageToGet}};

    $http.get(url, config)
        .success(function (data) {
            $scope.finishAjaxCallOnSuccessAssigned(data, 	null, false);
        })
        .error(function () {
            $scope.state = 'error'; 
        });
};

}
```

Aby wywołać daną funkcję z kontrolera musimy zbindować np. przycisk:
```#javascript

$scope.exit = function (modalId) {
    $(modalId).modal('hide');

    $scope.topic = {};
    $scope.errorOnSubmit = false;
    $scope.errorIllegalAccess = false;
    $scope.displayValidationError = false;
};
```

A w kontrolerze zadeklarować
```#javascript
$scope.exit = function (modalId) {
    $(modalId).modal('hide');

    $scope.topic = {};
    $scope.errorOnSubmit = false;
    $scope.errorIllegalAccess = false;
    $scope.displayValidationError = false;
};
```

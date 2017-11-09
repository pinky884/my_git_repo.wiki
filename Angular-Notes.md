*Angular JS bootstapping an application*:
If you have included angular JS in your script element in HTML, after loading the script file the callback is invoked by angular and will look for ng-app directive in your html to bootstap the application.
Angular application bootstap can be done in 2 ways:
1. Automatically - By including in <html> element
2. Manually - By including in <body> element or <div> element. You will have to manually invoke the bootstap process by using the below code.
    <!doctype html>
    <html>
    <body>
    <div ng-controller="MyController">
        Hello {{greetMe}}!
    </div>
    <script src="http://code.angularjs.org/snapshot/angular.js"></script>

    <script>
        angular.module('myApp', [])
        .controller('MyController', ['$scope', function ($scope) {
            $scope.greetMe = 'World';
        }]);

        angular.element(function() {
        angular.bootstrap(document, ['myApp']);
        });
    </script>
    </body>
    </html>


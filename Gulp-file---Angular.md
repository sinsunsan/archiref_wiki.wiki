* https://github.com/olov/ng-annotate 
automatically annotatate dependency injection, no more need to do it by hand.
angular.module("MyMod").controller("MyCtrl", ["$scope", "$timeout", function($scope, $timeout) {
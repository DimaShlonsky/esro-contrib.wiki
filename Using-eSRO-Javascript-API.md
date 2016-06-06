# Using eSRO JS API

The JS API allows you to perform operations on the server using from the client using JavaScript code.

## Getting the client
The API is available on all eSRO pages. To use it you first need to get the client object. The API contains clients for multiple API versions, so for example to get the 0.1 version you need to call:

    var apiClient = $eSRO.api["0.1"];

You can also simply get `$eSRO.api` which will return the latest version, however it is strongly advised to explicitly specify a version because future versions are not guaranteed to be backward compatible and can break your code after upgrade. The current version is 0.1.

## Calling a method

To execute an operation you need to call the `call` function of the API. It accepts the name of the operation (aka method) as the first argument and returns an `asyncResult` object which contains a [promise](http://api.jquery.com/promise/) object:

	$eSRO.api["0.1"].call("TicketingController.GetAvailableShows").promise
	.done(function (result) {
		console.log(result);
	})
	.fail(function (objErr) {
		console.log(objErr.message)
	});

The promise is resolved with an argument that contains the result of the operation. If the call fails, the promise is rejected with an error object as an argument. The error object contains the `message` field, `type` field plus some additional fields depending on the error.

##Calling a method with arguments

Most methods require arguments. You can supply them as the second argument of the `call` function as an object where field names are the names of the arguments. Optional arguments can be omitted from the arguments object. If no arguments required you can use `undefined` or `{}`

	$eSRO.api["0.1"]
	.call("TicketingController.GetAvailableShows", {
		fromDate : today,
		toDate : today
	}).promise
	.done(function (result) {
		console.log(result);
	})
	.fail(function (objErr) {
		console.log(objErr.message)
	});

## Calling a method with ajax options

You can supply options in the third argument of `call`.

	$eSRO.api["0.1"].call("TicketingController.GetAvailableShows", undefined, {
		cache : 60,
		pleaseWaitDelay : false
	}).promise
	.done(function (result) {
		console.log(result);
	});

Some options have special meaning, but others are passed as-is to the jQuery XHR object that is used to send the HTTP request. Some of the special options are:

* `cache` - seconds to allow the result to be cached in the browser or `false` to disable
* `secure` - send the request via HTTPS even when the current page was served over HTTP
* `pleaseWaitDelay` - not actually an API option but it tells eSRO how many milliseconfs to wait until popping up the 'waiting' indicator. Set to `false` to disable it entirely.

## Calling a method with a callback

You can opt to pass the callback as an argument (either third or fourth). It will be called with the same `asyncResult` argument as the `call` function returns;

	var today = new Date();
	$eSRO.api["0.1"].call("TicketingController.GetAvailableShows", {
		fromDate : today,
		toDate : today
	}, function (ar) {
		try {
			var result = ar();
			console.log(result);
		} catch (err) {
			console.log(err.message);
		}
	});

The `asyncResult` can be called as a function. It will return the result of the operation if it was successful or throw an error otherwise. The error object has the same structure as before.

## Other uses

If you need to, you can call a method synchronously, although it is usually a bad idea to do in production code. To do so, pass a falsy `async` option to the XHR. The `call` function returns `asyncResult` so you can invoke it straight away:

    $eSRO.api["0.1"].call("TicketingController.GetAvailableShows",undefined, {async:false})();

If you need to have access to the XHR object, you can get it from `asyncResult.xhr`:

	$eSRO.api["0.1"].call("TicketingController.GetAvailableShows",
		undefined,
		function (ar) {
		try {
			console.log(ar.xhr.status);
			var result = ar();
			console.log(result);
		} catch (err) {
			console.log(err);
		}
	})

Remember that `call` returns the `asyncResult` as well, so you can use it wherever.

## Attaching events

You can attach an event handler to be run when the API executes a method. This is done using the `bind` method. You can bind an event either before or after a method is called. The name of the event is the name of the method, but with the namespace at the end and either the "before" or "after" prefix at the beginning. For example:

	$eSRO.api.bind("afterGetAvailableShows.TicketingController", function (esroApiEvent, status, data, xhrError, xhr) {
		//whatever
	})

	$eSRO.api.bind("beforeGetAvailableShows.TicketingController", function (esroApiEvent, nothing, data) {
		console.log(arguments);
		return false; //this will prevent the call from executing
	})

You can also bind events to all calls, without specifying a method name

	$eSRO.api.bind("beforeCall", function (esroApiEvent,  xhrOptions) {
		console.log("nope");
		return false; //cancel the call
	})

	$eSRO.api.bind("afterCall", function (esroApiEvent, xhr) {
		console.log(arguments);
	})

The `esroApiEvent` object contains the event name and the data, if available. You can also set its `cancel` property to `true` to abort the call in the 'before' handlers.
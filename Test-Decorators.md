MxUnit was given the ability to write test decorators by Mark Mandel in version 2.1.1. These allow you to add flexible behaviors to your tests. Currently there are "four decorators":https://github.com/mxunit/mxunit/tree/master/framework/decorators in the repo:


## AlphabeticallyOrderedTestsDecorator

Sometimes you want to run tests in a certain order and this decorator will run your tests in a suite in alphabetical order. Add it like so:

```
<cfcomponent extends="mxunit.framework.TestCase" mxunit:decorators="mxunit.framework.decorators.AlphabeticallyOrderedTestsDecorator"> 
```

## DataProviderDecorator

Sometimes you want to run the same set of code on a set of data to test various conditions. This can reduce the repetition of tests you write without decreasing coverage. The DataProviderDecorator decorates an individual test case unlike the AlphabeticallyOrderedTestsDecorator above. Use it like this:

```
<cfset gateways = ["stripe", "braintree", "paypal"] />

<cffunction name="testGateways" mxunit:dataprovider="gateways">
	<cfargument name="gw" type="any" required="true" />

	<cfset debug(arguments.gw) /> <!--- would print stripe, then braintree, then paypal --->
</cffunction>
```

You could imagine getting a little more sophisticated with the data you pass in to include your result condition:

```
<cfset gateways = [{a: 2, b: 2, result: 4}, {a: 3, b: 3, result: 9}, {a: 4, b: 2, result: 8}] />

<cffunction name="testGateways" mxunit:dataprovider="gateways">
	<cfargument name="a" type="any" required="true" />
	<cfargument name="b" type="any" required="true" />
	<cfargument name="result" type="any" required="true" />

	<cfset assertTrue(a * b EQ result, "Expected #a# * #b# = #result#, got: #a * b#") />
</cffunction>
```

## OrderedTestDecorator

Rather than alphabetical order, run your tests in an arbitrary order with this decorator by adding a numerical "order" attribute to each test case in your suite. E.g.:

```
<cfcomponent extends="mxunit.framework.TestCase" mxunit:decorators="mxunit.framework.decorators.OrderedTestsDecorator"> 

  <cffunction name="myTest1" order="2">...</cffunction>

  <cffunction name="myOtherTest" order="3">...</cffunction>

  <cffunction name="myFirstTest" order="1">...</cffunction>

</cfcomponent>
```

This would run your tests in the order of: myFirstTest, myTest1, myOtherTest.

## TransactionRollbackDecorator

If you need to test against data in your database, but don't want your test to modify the underlying data, you can use this decorator to automatically wrap your tests in a transaction and roll them back. This is typically  faster than restoring a fresh database on each test run so can have performance advantages as well.

Just add it to your test suite and all cases will be protected:

```
<cfcomponent extends="mxunit.framework.TestCase" mxunit:decorators="mxunit.framework.decorators.TransactionRollbackDecorator">
```

''NOTE'': In CF9 and above, you can use this around code that has nested <cftransaction>s, however, you must not explicitly call <cftransaction action="commit"> or your modifications will still be committed to the database despite the outer rollback.
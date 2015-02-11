If you want your esper to perform custom Aggregator, this is just what you are looking for.

**Assuming to you have previously used Esper within Jetstream.** Lets obviously go step by step:
##### Custom Aggregation function
<p align="justify"> <b>Understand</b> the steps in <a href="http://esper.codehaus.org/nesper-4.1.0/doc/reference/en/html/extension.html#custom-aggregation-function">Custom Aggregation Functions</a> to make your <a href="https://github.scm.corp.ebay.com/data-infra-svcs/Jetstream/blob/master/jetstreamframework/src/test/java/com/ebay/jetstream/event/esper/customaggregate/MyConcatAggregationFunction.java">MyConcatAggregationFunction.java</a>.</p>

##### Custom Aggregation-function factory
<p align="justify">Then make your <a href="http://svn.codehaus.org/esper/esper/trunk/examples/runtimeconfig/src/main/java/com/espertech/esper/example/runtimeconfig/MyConcatAggregationFunctionFactory.java">function factory</a>. Perform any validation if required. Call you Aggregator function inside the newAggregator().</p>

##### Configuration
<p align="justify">That done, you will now have to inject these into the JetstreaConf xml file. Add something like below inside EsperConfiguration bean.</p>   
```xml   
    <property name="pluginAggregationFunctions">
    	<list>
    		<bean class="com.espertech.esper.client.ConfigurationPlugInAggregationFunction">
    			<property name="name" value="concat1"></property>
    			<property name="factoryClassName" value="com.ebay.jetstream.event.esper.customaggregate.MyConcatAggregationFunctionFactory"></property>
    		</bean>
    		<bean class="com.espertech.esper.client.ConfigurationPlugInAggregationFunction">
    			<property name="name" value="concat2"></property>
    			<property name="factoryClassName" value="com.ebay.jetstream.event.esper.customaggregate.MySecondConcatAggregationFunctionFactory"></property>
    		</bean>
    	</list>
    </property>
```   
<p align="justify">You are allowed to define multiple aggregation functions and add to the list. Remember you need to define Aggregation function and factory for every other function you define.</p>

##### Esper
You can now use **concat1** defined above.
```
select id, concat2(field1) as conOutput from ESPTestEvent1 ;
````
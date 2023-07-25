<h1 align="center">wildfly-discovery test plan</h1>

<!-- TOC -->
  * [Tests for component classes](#tests-for-component-classes)
    * [Test methodology](#test-methodology)
    * [Component classes to be tested](#component-classes-to-be-tested)
  * [Tests for discovery behavior](#tests-for-discovery-behavior)
<!-- TOC -->

## Tests for component classes
Some classes in wildfly-discovery project are relatively self-contained, and form the basic building blocks of discovery tasks.
This section outlines the plans for verifying these component classes. These classes are under the package `org.wildfly.discovery`,
and are referenced with their simple class names. 

### Test methodology
Generally the following types of tests should be written for each class:

* basic contract of overriding java object methods:
  * equals
    * equals(self)
    * equals(other)
    * other.equals(this)
    * equals(null)
    * equals(clone)
    * equals(otherType)
  * hashcode
    * compare to clone.hashcode()
  * toString
    * at least no exception
    * compare to an expected output
  * clone, if cloneable
* builder and factory methods
* inherited public methods
* declared public methods
* important non-public methods

### Component classes to be tested
* `AttributeValue` and its children
  * `BooleanAttributeValue`
  * `NumericAttributeValue`
  * `StringAttributeValue`
  * `OpaqueAttributeValue`
* `FilterSpec` and its children
  * `GreaterEqualFilterSpec`
  * `LessEqualFilterSpec`
  * `AnyFilterSpec`
  * `AllFilterSpec`
  * `NotFilterSpec`
  * `SubstringFilterSpec`
  * `EqualsFilterSpec`
  * `HasFilterSpec`
  * `BooleanFilterSpec`
* classes related to service description and registration
  * `ServiceDesignation`
  * `ServiceURL`
  * `ServiceType`
  * `ServicesQueue` and `BlockingQueueServicesQueue`
  * `ServiceDescription`
  * `ServiceRegistration` and `AggregateServiceRegistration`
* classes related to configuration and its parsing
  * `ExternalDiscoveryConfigurator` and `DiscoveryXmlParser`
  * `InvalidDiscoveryConfigurationException`
* classes for discovery invocation
  * `DiscoveryRequest`
  * `DiscoveryResult`
* Discovery provider and registration provider classes
  * `StaticDiscoveryProvider`
  * `MutableDiscoveryProvider`
  * `AggregateDiscoveryProvider`
  * `MutableRegistryProvider`
  * `AggregateRegistryProvider`
  * `LocalRegistryAndDiscoveryProvider`
  * `LocalRegistryAndDiscoveryProvider`

## Tests for discovery behavior
Set up various discovery and registry providers, perform discovery with various filter specs, and verify that the discovery results meet expectation.

### discovery providers:
* `StaticDiscoveryProvider`
* `MutableRegistryProvider`
* `MutableDiscoveryProvider`
* `LocalRegistryAndDiscoveryProvider`
* `AggregateRegistryProvider`
* `AggregateDiscoveryProvider`

### discovery parameters:
* various `FilterSpec` instances
* various `ServiceType` instances
* various `ServiceDescription` instances
* various timeout values
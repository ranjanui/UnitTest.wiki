## Introduction:
* Behaviour Driven Development platform for javascript testing
* Does not depends upon any javascript platform
* Does not require a DOM

#### Suites:
* Global Jasmine function takes two param- String(title), function

#### Specs:
* Defined by calling the Jasmine Global Function it, takes a String(title) and function as a parameter.
*since describe and it blocks are functions, they can contain

```
describe('A Suite', function(){
  it('contains specs with an expectation', function(){
    expect(true).toBe(true);
  })
})
```
#### Expectation:
* Built with the function expect(), that takes a value called **actual value**
* It is chained with matcher function, that takes **expected value**

#### Matcher
* Implements boolean comparison between actual value and expected value
* for negative assertion chained with not before calling matcher

```
describe('toBe matcher comparision with ===', function(){
  it("has a positive case", function(){
    expect(true).toBe(true);
  });
  it("has a negative case", function(){
    expect(false).toBe(true);
  });
})
```
* Jasmine has a rich set of matcher, even we can write our own custom matcher

```
**Matchers**
- expect(true).toBe(true) //for boolean
- expect(true).not.toBe(false)
- expect(12).toEqual(12) // for number
- expect(message).toMatch(/bar/); // message = "foo bar baz" match regex
- expect(a.foo).toBeDefined(); // a = {foo: "test"} check for defined
- expect(a.bar).not.toBeDefined(); // check for not to be defined
- expect(a.bar).toBeUndefined(); // check for undefined
- expect(null).toBeNull(); // check for null
- expect(foo).toBeTruthy(); //casting boolean for truthy, var foo = "foo"; var a;
- expect(a).not.toBeTruthy();//casting boolean for not truthy
- expect(a).toBeFalsy();
- expect(foo).not.toBeFalsy();
- expect(a).toContain("bar"); //var a = ["foo", "bar", "baz"]; match element in array
- expect(a).not.toContain("quxx");
- expect(a).toContain("bar"); //var a = "foo bar baz"; works for finding substring
- expect(e).toBeLessThan(pi);
- expect(pi).not.toBeLessThan(e);
- expect(pi).toBeGreaterThan(e);
- expect(e).not.toBeGreaterThan(pi);
- expect(pi).not.toBeCloseTo(e, 2);
- expect(pi).toBeCloseTo(e, 0);
- expect(foo).not.toThrow();
- expect(bar).toThrow();
- expect(foo).toThrowError("foo bar baz");
```

* Grouping Related specs in to describe
```
describe("A spec", function() {
  it("is just a function, so it can contain any code", function() {
    var foo = 0;
    foo += 1;

    expect(foo).toEqual(1);
  });

  it("can have more than one expectation", function() {
    var foo = 0;
    foo += 1;

    expect(foo).toEqual(1);
    expect(true).toEqual(true);
  });
});
```
#### Setup and Teardown
* to help test suite dry
* jasmine provide beforeEach and afterEach, called once after each specs
* Variable - at the top 
* beforeEach - for initialization
* afterEach - for resetting variables
* **this** variable - share variable among beforeEach, it and afterEach through this keyword for a particular specs
```
describe("A spec", function() {
  beforeEach(function() {
    this.foo = 0;
  });

  it("can use the `this` to share state", function() {
    expect(this.foo).toEqual(0);
    this.bar = "test pollution?";
  });

  it("prevents test pollution by having an empty `this` created for the next spec", function() {
    expect(this.foo).toEqual(0);
    expect(this.bar).toBe(undefined);
  });
});
```

#### Nesting Describe block
```
describe("A spec", function() {
  var foo;

  beforeEach(function() {
    foo = 0;
    foo += 1;
  });

  afterEach(function() {
    foo = 0;
  });

  it("is just a function, so it can contain any code", function() {
    expect(foo).toEqual(1);
  });

  it("can have more than one expectation", function() {
    expect(foo).toEqual(1);
    expect(true).toEqual(true);
  });

  describe("nested inside a second describe", function() {
    var bar;

    beforeEach(function() {
      bar = 1;
    });

    it("can reference both scopes as needed", function() {
      expect(foo).toEqual(bar);
    });
  });
});
```

#### Disabling suites 
* Using xdescribe
```
xdescribe("A spec", function() {
  var foo;

  beforeEach(function() {
    foo = 0;
    foo += 1;
  });

  it("is just a function, so it can contain any code", function() {
    expect(foo).toEqual(1);
  });
});
```

#### Pending Specs
* using xit
* any specs declared without a function block marked as pending specs
* calling pending function in specs function block
```
describe("Pending specs", function() {
  xit("can be declared 'xit'", function() {
    expect(true).toBe(false);
  });

  it("can be declared with 'it' but without a function");
  
  it("can be declared by calling 'pending' in the spec body", function() {
    expect(true).toBe(false);
    pending();
  });
});
```
 
### Spies
* Jasmine has test double function called spies.
* spies can stubs any function and track calls to it and all its arguments
* exists where it is defined, describe or it block
* Special matchers required to interact with spies - toHaveBeenCalled, toHaveBeenCalledWith, 


### Unit test $http service
* suppose we need to unit test below test, we need to use ngMock’s $httpBackend.when function
```
$http.get('http://localhost/foo')
  .success(function(data, status, headers, config) {
    $scope.valid = true;
    $scope.response = data;
  })
  .error(function(data, status, headers, config) {
    $scope.valid = false;
});
```

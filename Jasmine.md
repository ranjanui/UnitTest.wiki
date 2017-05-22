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



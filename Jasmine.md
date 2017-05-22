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




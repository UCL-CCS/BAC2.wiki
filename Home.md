# Binding Affinity Calculator v2 Development Wiki

## Design resources 

* [[BAC 2 Development Overview|DevelopmentOverview]]
* [[BAC 2 Development Schedule|DevelopmentSchedule]]
* [[Proposed New BAC Design|Proposed-new-modular-BAC-design]]
* [[API Specification|APISpec]] 
* [[Overview of BAC usage models|Overview-of-BAC-usage-models]]

## Coding notes
* Code should support Python 3.6
* Python code should be formatted to [PEP8](https://www.python.org/dev/peps/pep-0008/) compliance
* Functionality should be implemented in a [[modular|APISpec]], object oriented way. 
* Each class should be saved to its own file, and __init.py__ should be configured such classes can be imported with the module name, e.g.: 

```python
    from classone import ClassOne
    from classtwo import ClassTwo
```

## Links from the olden times

[[Useful background|Previous-development-information]]